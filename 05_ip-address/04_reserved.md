# Reserved (Özel Amaçlı) IP Aralıkları

Ne private ne de normal public sayılan; belirli teknik işlevler için **IANA tarafından ayrılmış** aralıklardır. Normal bir cihaza elle verilmezler; yalnızca `100.64.0.0/10` bloğunu operatörler CGNAT için abonelerine dağıtır.

| Aralık | CIDR | Açıklama | RFC |
|---|---|---|---|
| 0.0.0.0 – 0.255.255.255 | /8 | "Bu ağ" — hedef adres olarak kullanılmaz; `0.0.0.0` henüz IP'si olmayan cihazın kaynak adresidir (örn. DHCP Discover). Ayrıca default route'ta (`0.0.0.0/0`) ve sunucu programlarında "tüm arayüzleri dinle" anlamında kullanılır | RFC 1122 |
| 100.64.0.0 – 100.127.255.255 | /10 | Shared Address Space — ISP'lerin CGN (Carrier-Grade NAT) altyapısı için ayrılmıştır | RFC 6598 |
| 127.0.0.0 – 127.255.255.255 | /8 | Loopback — cihazın kendisi (`127.0.0.1`, localhost). Paket cihazdan dışarı çıkmaz; yerel servis testlerinde kullanılır | RFC 1122 |
| 169.254.0.0 – 169.254.255.255 | /16 | Link-local / APIPA — DHCP bulunamazsa otomatik atanır | RFC 3927 |
| 192.0.0.0 – 192.0.0.255 | /24 | IETF protokol atamaları | RFC 6890 |
| 192.0.2.0 – 192.0.2.255 | /24 | TEST-NET-1 — dokümantasyon ve örnekler için ayrılmış, gerçek trafikte kullanılmaz | RFC 5737 |
| 192.88.99.0 – 192.88.99.255 | /24 | IPv6'dan IPv4'e geçiş (kullanımdan kalktı) | RFC 7526 |
| 198.18.0.0 – 198.19.255.255 | /15 | Ağ cihazı benchmark testleri | RFC 2544 |
| 198.51.100.0 – 198.51.100.255 | /24 | TEST-NET-2 — dokümantasyon ve örnekler için ayrılmış, gerçek trafikte kullanılmaz | RFC 5737 |
| 203.0.113.0 – 203.0.113.255 | /24 | TEST-NET-3 — dokümantasyon ve örnekler için ayrılmış, gerçek trafikte kullanılmaz | RFC 5737 |
| 224.0.0.0 – 239.255.255.255 | /4 | Multicast — grup yayınları | RFC 5771 |
| 240.0.0.0 – 255.255.255.254 | /4 | Gelecek kullanım, deneysel | RFC 1112 |
| 255.255.255.255 | /32 | Sınırlı broadcast — tüm ağa yayın | RFC 919 |

> 💡 **Not:** Bu aralıklar özel amaçlı (reserved) olduğu için classful A/B/C sınıf ayrımı yapılmaz. Tabloda bilinçli olarak sınıf sütunu bulunmamaktadır.

> 💡 **Not:** TEST-NET aralıkları (`192.0.2.x`, `198.51.100.x`, `203.0.113.x`) teknik dokümanlarda
> ve kitaplarda örnek IP olarak kullanılmak üzere ayrılmıştır — tıpkı telefon numaralarındaki
> `555-xxxx` gibi düşünebilirsiniz.
