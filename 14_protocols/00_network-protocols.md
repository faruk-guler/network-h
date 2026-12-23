# 📋 Ağ Protokolleri

## Protokol Nedir?

Bilgisayar ağlarında iletişim, rastgele gerçekleşen bir veri akışı değil, belirli kurallar çerçevesinde yönetilen bir süreçtir. Bu kurallar bütününe **Protokol** adı verilir. Protokoller, verinin nasıl paketleneceğini, nasıl adresleneceğini, nasıl iletileceğini ve hata durumunda ne yapılacağını tanımlar. Bir ağ protokolü, ağ üzerindeki iki veya daha fazla cihazın birbirini anlamasını sağlayan ortak dildir. Tıpkı insanların iletişim kurarken kullandığı dil bilgisi kuralları gibi, makineler de veri alışverişi yaparken protokol standartlarına uymak zorundadır.

## OSI Modeli ve Önemli Katmanlar

Protokoller genellikle OSI (Open Systems Interconnection) modelindeki yedi katmana göre sınıflandırılır. Her katman, bir üst katmana hizmet sunar ve kendine özgü protokollere sahiptir.

| Katman No | Katman Adı | Fonksiyon | Önemli Protokoller |
| :--- | :--- | :--- | :--- |
| 7 | Uygulama (Application) | Kullanıcı arayüzü ve ağ servisleri | HTTP, FTP, DNS, SSH, SMTP |
| 4 | Taşıma (Transport) | Veri akış kontrolü ve hata denetimi | TCP, UDP |
| 3 | Ağ (Network) | Yönlendirme ve mantıksal adresleme | IP (IPv4/IPv6), ICMP|
| 2 | Veri Bağlantı (Data Link) | Fiziksel adresleme (MAC) | Ethernet, ARP, Switch protokolleri |

> 💡 Katman 5 ve 6'nın görevlerini (oturum, şifreleme, format) TCP/IP dünyasında çoğunlukla uygulamalar ve TLS gibi ara protokoller üstlenir; bu yüzden tabloda ayrı satır verilmemiştir.
>
## En Yaygın Ağ Protokolleri

### Uygulama Katmanı Protokolleri

* **HTTP/HTTPS (HyperText Transfer Protocol):** Web sayfalarının tarayıcılara iletilmesini sağlar. HTTPS, veriyi TLS/SSL ile şifreleyerek güvenli hale getirir.
* **DNS (Domain Name System):** Alan adlarını (google.com) IP adreslerine (142.250.185.78) dönüştürür.
* **SSH (Secure Shell):** Uzaktaki bir sunucuya güvenli ve şifreli komut satırı erişimi sağlar.
* **DHCP (Dynamic Host Configuration Protocol):** Ağdaki cihazlara otomatik olarak IP adresi, alt ağ maskesi ve ağ geçidi atar.

### Taşıma Katmanı Protokolleri

İletişimin karakterini belirleyen iki ana protokol vardır:

1. **TCP (Transmission Control Protocol):** Bağlantı temellidir. Veriyi uygulamaya eksiksiz ve sıralı verir; bunu sağlayamazsa bağlantı hata verir. (Örn: Web tarama, E-posta)
2. **UDP (User Datagram Protocol):** Bağlantısızdır. Düşük gecikme önceliklidir, veri kaybını denetlemez. (Örn: Video konferans, Online oyunlar)

### Ağ Katmanı Protokolleri

* **IP (Internet Protocol):** Veri paketlerinin kaynaktan hedefe yönlendirilmesini sağlar. IPv4 32-bit (Oktet bazlı), IPv6 ise 128-bit (Hextet bazlı) adresleme kullanır.
* **ICMP (Internet Control Message Protocol):** Ağdaki hata raporlama ve teşhis işlemlerinde kullanılır (Ping komutu gibi).

## Özet Tablo: Protokoller ve Portlar

| Protokol | Varsayılan Port | Protokol Türü | Kullanım Amacı |
| :--- | :--- | :--- | :--- |
| FTP | 20 (Data) / 21 (Kontrol) | TCP | Dosya Transferi |
| SSH | 22 | TCP | Güvenli Uzak Bağlantı |
| Telnet | 23 | TCP | Güvensiz Uzak Bağlantı (kullanılmamalı) |
| SMTP | 25 | TCP | E-posta Gönderimi |
| DNS | 53 | UDP / TCP | Alan Adı Çözümleme |
| DHCP | 67 / 68 | UDP | Otomatik IP Dağıtımı |
| HTTP | 80 | TCP | Web İçeriği İletimi |
| NTP | 123 | UDP | Ağ Zaman Senkronizasyonu |
| SNMP | 161 | UDP | Ağ Cihazı İzleme ve Yönetimi |
| HTTPS | 443 | TCP (HTTP/3'te UDP) | Güvenli Web İçeriği |
| RDP | 3389 | TCP | Uzak Masaüstü Bağlantısı |

---
> **Not:** Ağ dünyası yalnızca yukarıda bahsedilen birkaç protokolden ibaret değildir. Dosya aktarımı (*FTP*), uzaktan güvenli bağlantı (*SSH*), otomatik IP dağıtımı (*DHCP*), e-posta iletimi (*SMTP*) veya karmaşık cihaz yönlendirmeleri (*BGP, OSPF*) gibi çok çeşitli ihtiyaçlar için tasarlanmış **yüzlerce farklı protokol bulunmaktadır**.
