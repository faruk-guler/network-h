# 🕸 Ağ Modelleri

Ağ iletişiminin nasıl çalışacağını tanımlayan standart çerçevelerdir.
Farklı üreticilerin cihazlarının birbiriyle konuşabilmesi için ortak bir dil sağlarlar.

## 1. OSI Modeli (7 Katman)

ISO tarafından geliştirilen teorik referans modelidir.
"Veri nasıl iletilmeli?" sorusuna katmanlı bir cevap verir.
Pratikte doğrudan kullanılmaz; eğitim ve sorun giderme amaçlı referans olarak kullanılır.

| No | Katman | PDU | Görev | Örnek |
|---|---|---|---|---|
| 7 | Uygulama | Veri | Kullanıcıya en yakın katman | HTTP, FTP, DNS, SMTP |
| 6 | Sunum | Veri | Format, şifreleme, sıkıştırma | SSL/TLS, JPEG, ASCII |
| 5 | Oturum | Veri | Bağlantı açma/kapama/yönetme | NetBIOS, RPC |
| 4 | Taşıma | Segment | Uçtan uca iletim, hata kontrolü | TCP, UDP |
| 3 | Ağ | Paket | IP adresleme, yönlendirme | IP, ICMP, Router |
| 2 | Veri Bağlantı | Frame | MAC adresleme, hata tespiti | Ethernet, Switch |
| 1 | Fiziksel | Bit | Elektrik sinyali, kablo | UTP, Fiber, Hub |

---

## 2. TCP/IP Modeli (4 Katman)

DARPA tarafından geliştirilen ve pratikte kullanılan gerçek modeldir. OSI'den önce geliştirilmiştir ve ondan daha sadedir. İnternetin çalıştığı model budur.

| No | Katman | OSI Karşılığı | Örnek |
|---|---|---|---|
| 4 | Uygulama | OSI 5 + 6 + 7 | HTTP, FTP, DNS, SMTP |
| 3 | Taşıma | OSI 4 | TCP, UDP |
| 2 | İnternet | OSI 3 | IP, ICMP |
| 1 | Ağ Erişimi | OSI 1 + 2 | Ethernet, Wi-Fi |

---

> 💡 Günümüzde fiilen kullanılan tek model **TCP/IP'dir.** OSI ise öğretim ve sorun giderme amaçlı referans olarak yaşamaya devam eder.

