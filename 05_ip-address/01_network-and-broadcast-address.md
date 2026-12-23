# 🖧 Network ve Broadcast Adresleri

## 🖥️ Network Adresi

Alt ağın (subnet'in) kendisini tanımlayan adrestir; bir host'a atanamaz. Subnet'in ilk adresidir ve tüm host bitleri 0'dır. Routing tablolarında hedef ağ olarak bu adres geçer.

Örneğin, 192.168.1.0

- Her subnet'te bir Network adresi ve bir Broadcast adresi bulunur.
- Bu iki adres host'lara **atanamaz**. (İstisna: router'lar arası `/31` ve tek cihazı gösteren `/32`.)

---

## 📢 Broadcast Adresi

Bir subnet içindeki son IP adresi broadcast adresidir, bu adrese gönderilen paket tüm hostlara iletilir. Host bitlerinin tamamı 1 olduğunda oluşur.

## Local Broadcast Adresi

- Aynı anda yerel alanda tüm cihazlara veri göndermek için kullanılır.
- IP adresinin tüm bitleri binary "1" yapılarak elde edilir.

**Binary:** `11111111.11111111.11111111.11111111`

**Decimal:** `255.255.255.255`

> Router, local broadcast paketlerini hiçbir zaman başka ağa geçirmez.

**Örnek:** DHCP Discover bir broadcast'tir. DHCP sunucusu farklı ağdaysa broadcast bu sınırı aşamaz; bu durumda router üzerine **IP Helper (DHCP Relay)** yapılandırılarak istek sunucuya unicast olarak taşınır.

---

## Directed Broadcast Adresi

- Belirli bir network'te bulunan tüm cihazlara veri göndermek için kullanılır.
- IP adresinin kullanıcı için ayrılmış (host) bitlerinin tamamı binary "1" yapılarak elde edilir.

**Network:** `172.16.0.0/16`

**Directed Broadcast Adresi:** `172.16.255.255`

> Router, directed broadcast'i de varsayılan olarak geçirmez; local broadcast'ten farkı, istenirse ayarla açılabilmesidir. Saldırılarda kötüye kullanılabildiği için kapalı kalması önerilir.
