# Отчёт об ошибке / Bug report — PaShaKZ/rep9345-openwrt

Русская версия — для чтения и правок; английская — для публикации.

---

## Русская версия (для чтения и правок)

**Заголовок:** Режим репитера: relayd не получает кадры на Wi-Fi-интерфейсах (PACKET_RECV_TYPE против pkt_type в mac80211) — клиенты не получают DHCP-аренду от вышестоящего сервера

**Суть.** Штатный relayd (пакет `2020-04-25-f4d759be-1`; `/usr/sbin/relayd` на устройстве md5 `4c35fca3…` = стоковый ipk из IB OpenWrt 19.07.10) вешает на IP-сокет каждого интерфейса фильтр `PACKET_RECV_TYPE=BROADCAST|MULTICAST`. Опция 23 — специфична для OpenWrt: добавлена патчем ядра `pending-4.14/630-packet_socket_type.patch`, который входит в серию сборки этого ядра. При этом mac80211 **никогда** не выставляет `skb->pkt_type` на RX-кадрах (во всех версиях, включая 4.14.275 и master): все кадры остаются `PACKET_HOST` → ядро отбрасывает для relayd **все** кадры на Wi-Fi-интерфейсах → OFFER/ACK вышестоящего сервера (broadcast) до клиентов не доходят, аренда не завершается никогда.

Окружение: прошивка `release/rep9345_openwrt19.07.10_tiny8_fw-only_at0x20000.bin` (sha256 `d15564e8…`), ядро 4.14.275 + серия патчей OpenWrt 19.07.10. Топология: `wlan0` = STA-аплинк (192.0.2.0/24, DHCP-сервер 192.0.2.33, отвечает с broadcast-флагом); `wlan0-1` = AP `repiter-wifi` в `br-lan` (198.51.100.30/24); relayd `-I br-lan -I wlan0 -B -D`.

### Исправление (diff 1) — relayd `main.c`

```diff
--- a/main.c        project/relayd @ f4d759b (стоковый пакет OpenWrt 19.07.10)
+++ b/main.c
@@ -503,6 +503,17 @@ static void recv_bcast_packet(struct uloop_fd *fd, unsigned int events)
 		if (!pktlen)
 			break;
 
+		/* сокет теперь видит и unicast-кадры (PACKET_HOST);
+		 * ретранслируем только broadcast/multicast — семантика старого фильтра */
+		{
+			struct ether_header *eh = (struct ether_header *) pktbuf;
+			if (pktlen < (int) sizeof(*eh))
+				continue;
+			if (memcmp(eh->ether_dhost, "\xff\xff\xff\xff\xff\xff", ETH_ALEN) &&
+			    !(eh->ether_dhost[0] & 0x01))
+				continue;
+		}
+
 		if (!forward_bcast && !forward_dhcp)
 			continue;
 
@@ -590,7 +601,12 @@ static int init_interface(struct relayd_interface *rif)
 #ifdef PACKET_RECV_TYPE
-	pkt_type = (1 << PACKET_BROADCAST) | (1 << PACKET_MULTICAST);
+	/* mac80211 не классифицирует RX-кадры: все кадры на интерфейсе = PACKET_HOST(0).
+	 * С маской BROADCAST|MULTICAST ядро отбрасывает на Wi-Fi-интерфейсах все кадры.
+	 * Добавлен PACKET_HOST: ядро пропускает RX-кадры, OUTGOING/OTHERHOST/LOOPBACK
+	 * по-прежнему отбрасываются (само-ретрансляция исключена). */
+	pkt_type = (1 << PACKET_HOST) | (1 << PACKET_BROADCAST) | (1 << PACKET_MULTICAST);
 	setsockopt(fd, SOL_PACKET, PACKET_RECV_TYPE, &pkt_type, sizeof(pkt_type));
 #endif
```

Эти же изменения — приложенный патч `relayd-packet-host-fix.patch`.

### Причина (diff 2) — ядро

```diff
--- a/net/packet/af_packet.c    OpenWrt 19.07.10: pending-4.14/630-packet_socket_type.patch
+++ b/net/packet/af_packet.c    (опция PACKET_RECV_TYPE=23 — в uapi только OpenWrt, в ванильном Linux её нет)
 static int packet_rcv(struct sk_buff *skb, ...)
 {
 	sk = pt->af_packet_priv;
 	po = pkt_sk(sk);
 
+	if (!(po->pkt_type & (1 << skb->pkt_type)))
+		goto drop;
+	/* relayd ставит po->pkt_type = BROADCAST|MULTICAST (=6);
+	 * все RX-кадры wifi = PACKET_HOST(0): 6 & (1<<0) = 0 → отбрасывается всё */
```

```diff
--- a/net/mac80211/rx.c    Linux 4.14.275 (то же в текущем master)
+++ b/net/mac80211/rx.c    ieee80211_deliver_skb()
 		if (rx->napi)
 			napi_gro_receive(rx->napi, skb);
 		else
 			netif_receive_skb(skb);
 	}
+	/* !!! В mac80211 нет ни одного присваивания skb->pkt_type на RX-пути
+	 * (единственное исключение — PACKET_OTHERHOST на monitor-путях, rx.c:588/3414).
+	 * Кадр остаётся PACKET_HOST — значение по умолчанию из memset в __alloc_skb(). */
```

```diff
--- a/net/ethernet/eth.c    eth_type_trans() — так классифицируют проводные драйверы
+++ b/net/ethernet/eth.c
 	if (unlikely(is_multicast_ether_addr_64bits(eth->h_dest))) {
 		if (ether_addr_equal_64bits(eth->h_dest, dev->broadcast))
 			skb->pkt_type = PACKET_BROADCAST;
 		else
 			skb->pkt_type = PACKET_MULTICAST;
 	}
 	else if (unlikely(!ether_addr_equal_64bits(eth->h_dest, dev->dev_addr)))
 		skb->pkt_type = PACKET_OTHERHOST;
+	/* проводной стек корректно выставляет тип по MAC назначения;
+	 * wifi-стек этого не делает — и фильтр relayd (diff 2.1) режет все кадры */
```

### Проверка на устройстве

- 2026-12-28, контрольный тест: поставленный relayd с `-d -d -d` + ping репитера на 192.0.2.33 — ядро получает ответы (ping 6/6), а IP-сокет relayd на wlan0 не видит ни одного кадра (unicast HOST отброшен маской → фильтрация активна).
- 2026-12-27, отладочный лог vendor-relayd (15 мин): wlan0 IP-сокет — 0 IP-кадров (`wlan0: forwarding` ×0) при рабочем ARP-сокете (30 reply); клиент 02:11:22:33:44:55 не завершает DHCP (апстрим видит DISCOVER/OFFER, нет REQUEST/ACK).
- После исправления (diff 1): клиент завершает DHCP за секунды (апстрим подтвердил DISCOVER→OFFER→REQUEST→ACK), дважды — включая перезагрузку репитера по питанию.

### Открытый вопрос

AP-сторона (`br-lan`): по той же логике клиентские broadcast там тоже HOST и должны отбрасываться маской, но в vendor-логе br-lan обработал 98 DHCP-запросов — возможно, это проводные порты (там `eth_type_trans` работает корректно). Нужна проверка Wi-Fi-клиентом.

---

## English version (для публикации)

**Title:** repeater mode: relayd receives no frames on Wi-Fi interfaces (PACKET_RECV_TYPE vs mac80211 pkt_type) — clients never get a DHCP lease from the upstream server

**Summary.** The stock relayd (package `2020-04-25-f4d759be-1`; `/usr/sbin/relayd` on the device, md5 `4c35fca3…`, is byte-identical to the stock OpenWrt 19.07.10 image-builder ipk) restricts each interface's IP socket with a `PACKET_RECV_TYPE=BROADCAST|MULTICAST` filter. Option 23 is OpenWrt-specific — added by the kernel patch `pending-4.14/630-packet_socket_type.patch`, which is part of this firmware's kernel series. At the same time, mac80211 **never** sets `skb->pkt_type` on RX frames (in every kernel version, including 4.14.275 and current master): all frames stay `PACKET_HOST` → the kernel drops **all** frames for relayd on Wi-Fi interfaces → the upstream server's OFFER/ACK (broadcast) never reach clients, and the lease never completes.

Environment: firmware `release/rep9345_openwrt19.07.10_tiny8_fw-only_at0x20000.bin` (sha256 `d15564e8…`), kernel 4.14.275 + OpenWrt 19.07.10 patch series. Topology: `wlan0` = STA uplink (192.0.2.0/24, DHCP server 192.0.2.33, replies with the broadcast flag set); `wlan0-1` = AP `repiter-wifi` bridged into `br-lan` (198.51.100.30/24); relayd `-I br-lan -I wlan0 -B -D`.

### The fix (diff 1) — relayd `main.c`

```diff
--- a/main.c        project/relayd @ f4d759b (stock OpenWrt 19.07.10 package)
+++ b/main.c
@@ -503,6 +503,17 @@ static void recv_bcast_packet(struct uloop_fd *fd, unsigned int events)
 		if (!pktlen)
 			break;
 
+		/* the socket now also sees unicast frames (PACKET_HOST);
+		 * relay only broadcast/multicast — semantics of the old kernel filter */
+		{
+			struct ether_header *eh = (struct ether_header *) pktbuf;
+			if (pktlen < (int) sizeof(*eh))
+				continue;
+			if (memcmp(eh->ether_dhost, "\xff\xff\xff\xff\xff\xff", ETH_ALEN) &&
+			    !(eh->ether_dhost[0] & 0x01))
+				continue;
+		}
+
 		if (!forward_bcast && !forward_dhcp)
 			continue;
 
@@ -590,7 +601,12 @@ static int init_interface(struct relayd_interface *rif)
 #ifdef PACKET_RECV_TYPE
-	pkt_type = (1 << PACKET_BROADCAST) | (1 << PACKET_MULTICAST);
+	/* mac80211 does not classify RX frames: every frame on the interface is
+	 * PACKET_HOST(0). With a BROADCAST|MULTICAST-only mask the kernel drops
+	 * all frames on Wi-Fi interfaces. PACKET_HOST added: RX frames pass,
+	 * OUTGOING/OTHERHOST/LOOPBACK are still dropped (no self-relay). */
+	pkt_type = (1 << PACKET_HOST) | (1 << PACKET_BROADCAST) | (1 << PACKET_MULTICAST);
 	setsockopt(fd, SOL_PACKET, PACKET_RECV_TYPE, &pkt_type, sizeof(pkt_type));
 #endif
```

Same changes as the attached patch `relayd-packet-host-fix.patch`.

### Root cause (diff 2) — kernel

```diff
--- a/net/packet/af_packet.c    OpenWrt 19.07.10: pending-4.14/630-packet_socket_type.patch
+++ b/net/packet/af_packet.c    (option PACKET_RECV_TYPE=23 exists only in OpenWrt uapi, not in vanilla Linux)
 static int packet_rcv(struct sk_buff *skb, ...)
 {
 	sk = pt->af_packet_priv;
 	po = pkt_sk(sk);
 
+	if (!(po->pkt_type & (1 << skb->pkt_type)))
+		goto drop;
+	/* relayd sets po->pkt_type = BROADCAST|MULTICAST (=6);
+	 * all wifi RX frames are PACKET_HOST(0): 6 & (1<<0) = 0 → everything is dropped */
```

```diff
--- a/net/mac80211/rx.c    Linux 4.14.275 (same in current master)
+++ b/net/mac80211/rx.c    ieee80211_deliver_skb()
 		if (rx->napi)
 			napi_gro_receive(rx->napi, skb);
 		else
 			netif_receive_skb(skb);
 	}
+	/* !!! mac80211 has no skb->pkt_type assignment anywhere on the RX path
+	 * (the only exception is PACKET_OTHERHOST on monitor paths, rx.c:588/3414).
+	 * The frame keeps PACKET_HOST — the default from the memset in __alloc_skb(). */
```

```diff
--- a/net/ethernet/eth.c    eth_type_trans() — how wired drivers classify frames
+++ b/net/ethernet/eth.c
 	if (unlikely(is_multicast_ether_addr_64bits(eth->h_dest))) {
 		if (ether_addr_equal_64bits(eth->h_dest, dev->broadcast))
 			skb->pkt_type = PACKET_BROADCAST;
 		else
 			skb->pkt_type = PACKET_MULTICAST;
 	}
 	else if (unlikely(!ether_addr_equal_64bits(eth->h_dest, dev->dev_addr)))
 		skb->pkt_type = PACKET_OTHERHOST;
+	/* the wired stack classifies by destination MAC correctly;
+	 * the wifi stack does not — and relayd's filter (diff 2.1) drops everything */
```

### On-device verification

- 2026-12-28, control test: shipped relayd with `-d -d -d` + ping from the repeater to 192.0.2.33 — the kernel receives the replies (ping 6/6), while relayd's wlan0 IP socket sees zero frames (unicast HOST dropped by the mask → filtering is active).
- 2026-12-27, debug log of the vendor relayd (15 min): wlan0 IP socket — 0 IP frames (`wlan0: forwarding` ×0) while the ARP socket worked (30 replies); client 02:11:22:33:44:55 never completed DHCP (upstream saw DISCOVER/OFFER, no REQUEST/ACK).
- After the fix (diff 1): a client completes DHCP within seconds (upstream confirmed DISCOVER→OFFER→REQUEST→ACK), twice — including after a full power cycle of the repeater.

### Open question

AP side (`br-lan`): by the same logic, client broadcasts are HOST there too and should be dropped by the mask, yet the vendor-era log shows br-lan processing 98 DHCP requests — possibly from wired ports (where `eth_type_trans` classifies correctly). Needs verification with a Wi-Fi client.
