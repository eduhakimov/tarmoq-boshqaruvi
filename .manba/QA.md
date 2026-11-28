# tarmoq-boshqaruvi — sifat nazorati (QA) jurnali

Topilmalar agentlar tomonidan aniqlanib, qo‘lda tekshirilib tuzatildi. Manba: `darslar/*.html`.

## 2026-11-28 · tarmoq-boshqaruvi_m1.jsonl
- m02 · low · til · TUZATILDI: Broken Uzbek: 'MAC ingni' is not a valid word form.
- m02 · low · fakt · TUZATILDI: IP total length in the simulator hex must equal 20 (IP)+20 (TCP)+449 (TLS+data) = 489 = 0x01e9, not 505.
- m02 · low · fakt · TUZATILDI: Matches the simulator payload sizes (20+20+5+444 = 489), not 505.
- m02 · low · til · TUZATILDI: Suffix -siz must be attached to the word: NATsiz.
- m03 · low · til · TUZATILDI: Suffix -siz written separately: 'siklsiz'.
- m03 · low · til · TUZATILDI: Suffix -siz written separately: 'siklsiz'.
- m03 · med · vidjet · TUZATILDI: Weighted-selection widget: with the preset weights 'Universitet kampusi' and 'Shahar provayderi' the top result is Yulduz (91/22 and 85/22), contradicting the preset explanations (daraxt/gibrid and op
- m03 · low · fakt · TUZATILDI: Table defines n as all nodes, but star is given as n links (that is n-1 if the centre is counted) while tree is n-1 for all nodes; definition is inconsistent.
- m05 · med · fakt · TUZATILDI: 'Relay access denied' is a permanent failure (Postfix: 554 5.7.1); 454/4xx means temporary failure and the sender would retry.
- m05 · med · fakt · TUZATILDI: Same: relay denial is a permanent 5xx error (554 5.7.1), not 454.
- m06 · med · boshqa · TUZATILDI: Hook title says 600 devices connect, but the body states the network is a /24 with only 254 addresses (and the fix /22 gives 1022); numbers contradict.
- m06 · med · fakt · TUZATILDI: Variant is infeasible: 180->/24 (256), 90->/25 (128), 35->/26 (64), 64 cameras->/25 (128, since /26 has only 62 hosts), 2 links->/30 x2 (8) = 584 addresses > /23 (512).
- m08 · low · fakt · TUZATILDI: show vlan brief example omits ports Fa0/13-20, which per the lab (Fa0/9-20 -> VLAN 30) must be listed; every port must appear in some VLAN.
- m08 · low · fakt · TUZATILDI: 8.3-jadval caption says every VLAN is a separate /24 subnet, but MEHMON-WIFI is /23.
- a16 · vidjet · TUZATILDI: filtr satri 390 px da «Tozalash» tugmasini ekrandan chiqarib yuborardi — flex-wrap qo‘shildi.

## 2026-11-28 · tarmoq-boshqaruvi_m2.jsonl
- m15 · med · til · TUZATILDI: Broken word 'ma’lumlarni' (meant 'known samples'); sentence is unclear.
- m15 · low · til · TUZATILDI: 'kryak' is Russian slang transliteration, not Uzbek; use plain Uzbek with English term in brackets.
- m14 · low · til · TUZATILDI: Uzbek spelling is 'stansiya' (as used elsewhere in the course, e.g. 'bazaviy stansiya').
- m13 · vidjet · RAD ETILDI: Label says 'Oylik (30 kun)' but code divides the yearly downtime by 12 (average 30.4-day month); 30-day month should be yearly*30/365. — kod o‘zgartirilmadi; yorliq «Oylik (o‘rtacha)» ga almashtirildi
- m13 · low · boshqa · TUZATILDI: PUE table leaves a gap between 1,8 and 2,0 (and the PUE widget treats 1,5..<2 as 'o‘rtacha'); also change the next row to 'Taxminan 2,0 va undan yuqori' is optional.
- m12 · low · fakt · TUZATILDI: Port 161 is the agent's listening port, not the manager's; the glossary wording is ambiguous/incorrect (quiz explanation is correct).
- m10 · low · fakt · TUZATILDI: In AD the forest (not the domain) is the security boundary; the domain is an administrative/replication boundary.
- m10 · low · vidjet · TUZATILDI: PowerShell blokidagi icacls buyrug‘ida cmd uslubidagi «^» davom belgisi «`» ga almashtirildi.
- m13 · low · vidjet · TUZATILDI: «Oylik (30 kun)» yorlig‘i hisobga mos «Oylik (o‘rtacha)» ga o‘zgartirildi.

## 2026-11-28 · tarmoq-boshqaruvi_a1.jsonl
- a08 · med · fakt · TUZATILDI: Variant 7: 250(/24=256)+100(/25=128)+70(/25=128)+12(/28=16)+2(/30=4)=532 manzil, /23 esa 512 — reja sig‘maydi, vazifa shartiga (‘sig‘adi’) zid. 50 ga almashtirilsa 468 bo‘ladi.
- a08 · med · fakt · TUZATILDI: Variant 11: 180(/24=256)+90(/25=128)+64(/25=128)+35(/26=64)+2+2(8)=584 manzil > /23 (512) — sig‘maydi. 30 va 20 bilan 456 bo‘ladi.
- a02 · low · fakt · TUZATILDI: Analizatordagi 12-kadr (HTTP GET, 123 bayt ilova ma’lumoti): 14+20+20+123 = 177 bayt; vidjet shuni ko‘rsatadi, moslashtirish topshirig‘idagi 186 mos emas.
- a03 · low · fakt · TUZATILDI: Savol matni noto‘g‘ri: CLOSE_WAIT ga o‘tgan server ACK ni oladigan emas, balki mijozning FIN iga ACK yuboradigan tomon; izoh (‘qarshi tomon FIN yubordi’) bilan ham mos emas.
- a06 · low · fakt · TUZATILDI: DORA ning birinchi ikki paketi Discover va Offer; Offer serverdan keladi (0.0.0.0 → broadcast emas). 0.0.0.0 → 255.255.255.255 bo‘lgani Discover va Request (1- va 3-paket) — laboratoriya yozuvida ham 
- a04 · low · til · TUZATILDI: Imlo: ‘quraolasiz’ — ikki so‘z, ‘qura olasiz’.
- a01 · low · til · TUZATILDI: Rus tilidagi (kirill) yozuv qoldig‘i lotin matn ichida; bitta inglizcha nom yetarli.
- a01 · low · boshqa · TUZATILDI: Qarama-qarshilik: .3–.9 zaxira deyilib, shu oraliqdagi .5 printerga berilgan.
- a01 · low · fakt · TUZATILDI: Mavjud bo‘lmagan, lekin lokal tarmoqdagi shlyuz (.100) uchun ARP javob bermasa, Windows ping ‘Request timed out’ emas, ‘Destination host unreachable’ qaytaradi (7-amaliydagi 3-sinov bilan ham mos bo‘l

## 2026-11-28 · tarmoq-boshqaruvi_a2.jsonl
- a14 · low · fakt · TUZATILDI: In SSH the RSA host key only signs/authenticates the server; session key exchange is done with (EC)DH, not RSA. The next sentence also lists RSA for key exchange generically, but for this SSH example 
- a18 · med · vidjet · TUZATILDI: Exercise 7 description says 'devices + 1 gateway' addresses, but tests/solution use soni+1+2 (e.g. konsol 6 -> /28, not /29; kvm 2 -> /29, not /30). A student following the text literally fails the te
- a18 · low · fakt · TUZATILDI: Variant (b): (1-0.998899)*525600 = 578.74, and the lesson's own Namuna 2 program prints '579 daqiqa/yil' (round); text says 578.
- a21 · med · vidjet · TUZATILDI: The trial is 'predict then check in the lab', but in the lab pcap packets 28-29 (10.0.0.77 -> 8.8.8.8 DNS) do not involve 10.0.0.10, so ip.addr != 10.0.0.10 shows 2 packets, not 'Hech biri'. The premi
- a21 · low · fakt · TUZATILDI: Contradicts the lesson's own trial, which says modern Wireshark (and the lab simulator) treat != as 'all values not equal', i.e. exactly 'unrelated to X'. The pitfall only applies to old versions.
- a17 · low · vidjet · TUZATILDI: ipconfig /all output realism: English labels with an Uzbek-formatted date is not what Windows prints; same for 'Lease Expires ... 29-noyabr, 2026-yil 08:02:11' (should be 'Sunday, November 29, 2026 8:
