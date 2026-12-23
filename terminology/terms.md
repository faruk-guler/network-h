# 📖 Ağ Terminolojisi Sözlüğü

> **Kaynaklar:**
>
> - https://www.farukguler.com  

---

## Bit

Dijital dünyanın en küçük bilgi parçasıdır; ya `0` ya da `1` olur. 8 tanesi yan yana gelince 1 **byte** eder.

## BGP (Border Gateway Protocol)

İnterneti oluşturan büyük ağların (AS) birbirine "bana şu adresler için gelebilirsin" dediği yönlendirme protokolüdür. Tier-1 operatörler yollarını onunla paylaşır, Anycast da onun sayesinde çalışır.

## Byte
8 bitlik pakettir. Dosya boyutları ve depolama alanı byte ile ölçülür (KB, MB, GB); Türkçede "bayt" diye okunur.

## Network Adresi

Bir ağın kendi adıdır: bloktaki ilk adrestir ve host bitlerinin hepsi 0'dır. `192.168.1.0/24` ağında bu adres `192.168.1.0`'dır. Ağın kendisini gösterdiği için hiçbir cihaza verilmez.

## Oktet (Octet)

IPv4 adresinde noktaların ayırdığı dört parçadan her biri. 8 bit uzunluğundadır, bu yüzden en az 0, en çok 255 olabilir. Boyutu bir **byte** ile aynıdır.

## Hextet

IPv6 adresinde iki noktaların (`:`) arasında kalan parça. 16 bittir, hexadecimal yazılır ve 0000–FFFF arasında değer alır; sekizi bir araya gelince tam adres oluşur.

## Nibble

Yarım byte, yani 4 bit. Tek bir hex karakteri tam bu kadar yer tuttuğu için binary ile hex arasında çeviri yaparken bitler dörderli ayrılır.

## Broadcast Adresi

"Bu ağdaki herkese" anlamına gelen adrestir; bloktaki son adrestir ve host bitlerinin hepsi 1'dir. `192.168.1.0/24` ağında `192.168.1.255`'e gönderilen paketi ağdaki tüm cihazlar alır.

---

## ACL (Access Control List)

Router veya switch'in kapısındaki davetli listesi. Her satır IP adresi, port ya da protokole bakıp "geçsin" veya "geçmesin" der; kurallar yukarıdan aşağıya okunur.

## Alt Ağ (Subnet)

Büyük bir ağdan ayrılmış, kendi adres aralığı olan daha küçük ağ. Örneğin muhasebe ve misafir cihazlarını ayrı subnet'lere koymak hem güvenliği artırır hem gereksiz trafiği azaltır.

## Alt Ağ Maskesi (Subnet Mask)

Bir IP adresinde ağ kısmının nerede bitip host kısmının nerede başladığını gösterir. `255.255.255.0` (`/24`) maskesinde ilk 24 bit ağı, kalan 8 bit o ağdaki cihazı anlatır.

## Ağ Geçidi (Gateway)

Cihazın, kendi ağında olmayan her adres için paketi teslim ettiği çıkış kapısı. Evde bu görevi modem/router yapar, adresi de çoğunlukla `192.168.1.1` gibidir.

## ARP (Address Resolution Protocol)

Yerel ağda "bu IP kimde, MAC adresin ne?" sorusunu sorup cevabı öğrenen protokoldür (RFC 826).

## APIPA (Automatic Private IP Addressing)

DHCP sunucusundan cevap gelmeyince cihazın kendi kendine seçtiği `169.254.x.x` adresi (RFC 3927). Bu adresle yalnızca aynı ağdaki cihazlara ulaşılır, internete çıkılmaz. Görüyorsanız DHCP tarafında bir sorun var demektir.

## Asimetrik Şifreleme

Birbirini tamamlayan iki anahtarla çalışır: herkese açık olan (public) ve yalnızca sahibinde duran (private). Biriyle kilitlenen ancak diğeriyle açılır. SSL/TLS ve SSH bağlantı kurarken bundan yararlanır.

## Atlama Sayısı (Hop Count)

Paketin hedefe varana kadar kaç router'dan geçtiği. **RIP** yolları yalnızca bu sayıya göre karşılaştırır ve en fazla 15 atlamaya izin verir; 16 "oraya gidilemez" demektir. Paketin üzerindeki TTL sayacından farklıdır.

## Bant Genişliği (Bandwidth)

Bir hattın saniyede taşıyabileceği en fazla veri miktarı; bps, Mbps veya Gbps ile yazılır. Yolun şerit sayısına benzer: şerit arttıkça aynı anda daha çok araç geçer. Sinyal dünyasında ise kullanılan frekans aralığının genişliğini anlatır.

## Binary (İkili)

Yalnızca `0` ve `1` ile sayı yazma düzeni (2 tabanı). Elektronik devre için en kolay ayrım "var / yok" olduğundan bilgisayarlar her şeyi böyle saklar.

## Bridge (Köprü)

İki ağ parçasını birleştiren **2. katman** (Veri Bağlantı) cihazı. Frame'deki MAC adresine bakar; hedef karşı taraftaysa geçirir, aynı taraftaysa geçirmez. Switch, çok portlu bir bridge'dir.

## BPDU (Bridge Protocol Data Unit)

Switch'lerin STP için kendi aralarında dolaştırdığı mesaj. Hangisinin Root Bridge olacağına ve hangi portun kapatılacağına bu mesajlara bakarak karar verirler.

## Yayın Alanı (Broadcast Domain)

Bir cihaz "herkese" diye seslendiğinde sesin ulaştığı alan. Switch bu sesi yayar, router ise **geçirmez**; bu yüzden her router arayüzü (ve her VLAN) ayrı bir yayın alanıdır.

## CIDR (Classless Inter-Domain Routing)

Adres bloklarını A/B/C sınıflarına bağlı kalmadan, ağ bitlerinin sayısını `/24` gibi yazarak tanımlama yöntemi. Hem ihtiyaca uygun boyda ağ açmayı hem de yan yana ağları tek satırda özetlemeyi sağlar.

## VLSM (Variable Length Subnet Mask)

Aynı ağı farklı boyda parçalara bölme: 100 cihazlık bölüme `/25`, iki router arasındaki hatta `/30` verilir. Herkes ihtiyacı kadar adres aldığı için israf azalır.

## Prefix (Önek)

Adresin ağı anlatan baş kısmı ve bunun kaç bit olduğu. `192.168.1.0/24` yazımında prefix uzunluğu 24'tür. Sayı büyüdükçe ağ küçülür: `/25`, `/24`'ün yarısı kadardır.

## A Kaydı (Address)

DNS'te "bu ismin IPv4 adresi şudur" diyen satır. Örneğin `google.com → 142.250.185.78`.

## AAAA Kaydı

A kaydının IPv6 için olanı: ismin karşısında 128 bitlik adres durur.

## CNAME Kaydı (Canonical Name)

DNS'te takma ad. `www.example.com → example.com` kaydı, "bunu soruyorsan asıl isim şu, ona bak" demektir.

## MX Kaydı (Mail Exchanger)

"Bu domain'in e-postası hangi sunucuya bırakılacak?" sorusunun cevabı. Birden fazla sunucu varsa yanındaki sayı sırayı belirler; küçük sayı önce denenir.

## NS Kaydı (Name Server)

Bir DNS bölgesinin (zone) resmî cevaplarını hangi sunucuların verdiğini yazar.

## PTR (Pointer) Kaydı

A kaydının tersi: elinizdeki IP'nin hangi isme ait olduğunu söyler. Ters DNS denen sorgu bu kaydı okur.

## QoS (Quality of Service)

Ağda kimin önce geçeceğini belirleyen kurallar. Hat dolduğunda görüntülü görüşme gibi beklemeye gelmeyen trafik öne alınır, büyük dosya indirmeleri sırasını bekler.

## MTU (Maximum Transmission Unit)

Bir arayüzün bölmeden gönderebildiği en büyük paketin boyu. Ethernet'te genellikle 1500 byte'tır.

## MSS (Maximum Segment Size)

Bir TCP segmentinin içine konabilecek en fazla veri; başlıklar bu sayıya dahil değildir. 1500 byte MTU'da IPv4 için çoğunlukla 1460 byte eder.

## PoE (Power over Ethernet)

Cihazın elektriğini de ağ kablosundan almasıdır. Tavandaki Access Point'e veya bahçedeki IP kameraya ayrıca priz çekmek gerekmez.

## RADIUS

Kullanıcı adı ve şifreleri tek merkezden denetleyen AAA protokolü (kimsin, neye iznin var, ne yaptın). Kurumsal Wi-Fi'ye veya VPN'e kendi hesabınızla girerken arkada çoğunlukla o çalışır.

## Access Point (AP)

Kablolu ağı havaya taşıyan cihaz: telefon ve dizüstüler ona Wi-Fi ile, o da switch'e kabloyla bağlanır.

## Access Port

Tek bir VLAN'a ayrılmış switch portu. Bilgisayar, yazıcı, kamera gibi uç cihazlar buraya takılır. Hangi VLAN'da olduğunu cihaz bilmez, o bilgiyi switch tutar.

## SNMP (Simple Network Management Protocol)

Router, switch, yazıcı gibi cihazlara uzaktan "durumun nasıl?" diye sorup cevap toplayan izleme protokolü. Port: UDP 161 (sorgu) / 162 (cihazın kendi gönderdiği uyarı).

## NTP (Network Time Protocol)

Bütün cihazların saatini aynı kaynağa göre ayarlar. Saatler tutmazsa loglar karışır, sertifikalar geçersiz görünebilir. Port: UDP 123.

## CDN (Content Delivery Network)

Bir sitenin kopyalarını dünyanın farklı yerlerindeki sunucularda tutan sistem. Sayfa uzaktaki asıl sunucu yerine size yakın olandan gelir, bu yüzden daha hızlı açılır.

## Overlay Network

Var olan ağın üstüne yazılımla kurulan sanal ağ. Cihazlar birbirine doğrudan bağlıymış gibi görünür, paketler aslında alttaki ağdan tünelle geçer. VPN buna örnektir.

## Underlay Network

Overlay'in altında kalan, paketleri gerçekten taşıyan fiziksel ağ: kablolar, switch'ler, router'lar ve bunların IP bağlantısı.

## Jumbo Frame

1500 byte'tan büyük veri taşıyan Ethernet frame'i; yaygın değer 9000 byte'tır. İşe yaraması için yoldaki bütün cihazların aynı ayarda olması gerekir.

## SDN (Software Defined Networking)

Kararı veren kısım (control plane) ile paketi taşıyan kısmın (data plane) birbirinden ayrıldığı ağ yaklaşımı. Cihazlara tek tek girmek yerine bütün ağ merkezdeki bir yazılımdan yönetilir.

## Collision (Çarpışma)

Aynı hattı paylaşan iki cihazın aynı anda konuşmaya başlaması. Sinyaller birbirine karışır, iki frame de bozulur ve yeniden gönderilir.

## CIA Üçlüsü (Confidentiality, Integrity, Availability)

Güvenlikte sorulan üç soru: Veriyi yalnızca yetkili mi görüyor (Gizlilik)? Veri yolda veya diskte değişmeden mi kaldı (Bütünlük)? İhtiyaç olduğunda sisteme ulaşılıyor mu (Erişilebilirlik)?

## Collision Domain

Çarpışmanın etkilediği alan. Hub ve repeater'a bağlı herkes aynı alandadır. Switch'in ve router'ın her portu ise ayrı bir alandır, yani çarpışma öbür porta geçmez.

## DNS Cache

Daha önce sorulan isimlerin cevabını bir süre akılda tutma. Aynı siteye tekrar girdiğinizde bilgisayar veya DNS sunucusu yeniden sormaz, cevabı hafızasından verir.

## FQDN (Fully Qualified Domain Name)

Bir makinenin hiçbir parçası eksik olmayan tam adı. `www` tek başına yetmez, `www.google.com` ise bir FQDN'dir.

## Connection-Oriented (Bağlantı Odaklı)

Önce karşı tarafla el sıkışan, sonra veri gönderen iletişim biçimi; telefon açmaya benzer. Gelen parçalar onaylanır, kaybolan yeniden gönderilir, hız alıcıya göre ayarlanır. **TCP** böyle çalışır.

## Connectionless (Bağlantısız)

Haber vermeden doğrudan gönderme; posta kutusuna kartpostal atmaya benzer. Hazırlık olmadığı için beklemeden başlar, ama ulaşıp ulaşmadığı bilinmez (best-effort). **UDP** böyle çalışır.

## Crossover Kablo

Bir ucu T568A, diğer ucu T568B dizilimiyle yapılan Ethernet kablosu. Eskiden aynı tür iki cihazı (PC–PC, switch–switch) bağlamak için şarttı; bugünkü portların çoğu bunu kendi ayarlar (Auto-MDIX).

## Dekapsülasyon (De-encapsulation / Dekapsülleme)

Alıcı tarafta paketin kat kat açılması. Her katman kendi başlığını okur, çıkarır ve içindekini bir üst katmana verir; enkapsülasyonun tersidir.

## DHCP (Dynamic Host Configuration Protocol)

Ağa bağlanan cihaza IP adresi, maske, gateway ve DNS bilgisini kendiliğinden veren protokol. Siz Wi-Fi'ye bağlanırsınız, ayarları o yapar. **Port:** UDP 67 (Server) / UDP 68 (Client).

## DORA

DHCP'de adres almanın dört adımı: **D**iscover ("sunucu var mı?") → **O**ffer ("şu adresi vereyim") → **R**equest ("onu istiyorum") → **A**cknowledge ("senindir"). Cihazın daha adresi olmadığından Discover ve Request herkese (broadcast) gider.

## DHCP Relay

DHCP isteğini başka ağdaki sunucuya ulaştıran aracı. İstek broadcast olduğu için router'ı geçemez; relay onu alır ve doğrudan sunucuya iletir.

## Lease Time (Kiralama Süresi)

DHCP'nin verdiği adresi kullanma süresi; adres satılmaz, kiralanır. Sürenin yarısında cihaz aynı sunucudan uzatma ister (Renew/T1), %87,5'inde bulabildiği herhangi bir sunucuya sorar (Rebind/T2). Uzatamazsa adres havuza döner.

## DMZ (Demilitarized Zone)

Dışarıya açık sunucuların (web, e-posta gibi) konduğu ara bölge. İnternetten buraya girilebilir ama buradan iç ağa geçiş sınırlıdır; sunuculardan biri ele geçirilse bile iç ağ korunur.

## DoS / DDoS (Denial of Service)

Bir servisi istek yağmuruna tutup gerçek kullanıcılara cevap veremez hâle getirme saldırısı. Tek kaynaktan gelirse DoS, binlerce cihazdan aynı anda gelirse DDoS denir.

## DNS (Domain Name System)

İnternetin telefon rehberi: siz ismi yazarsınız, o numarayı (IP) bulur. `google.com` → `142.250.185.78`. **Port:** UDP/TCP 53.

## Dual-Stack

Cihazın hem IPv4 hem IPv6 adresi taşıması. Karşı taraf hangisini destekliyorsa o kullanılır; IPv6'ya geçişte en sık başvurulan yol budur.

## NAT64 / DNS64

Yalnızca IPv6 kullanan cihazın IPv4 sunucuya ulaşmasını sağlayan ikili. DNS64 sunucu için IPv6 biçiminde bir adres üretir, NAT64 de paketi IPv4'e çevirir.

## Ethernet

Kablolu yerel ağların ortak dili (IEEE 802.3). Kabloyu, hızı ve frame'in biçimini tanımlar. İlk yıllardaki paylaşılan hatlarda çarpışmaları CSMA/CD ile yönetirdi; bugünün full-duplex switch'li ağlarında buna gerek kalmaz.

## Fast Ethernet

Ethernet'in 100 Mbps'lik sürümü (IEEE 802.3u). Kendinden önceki 10 Mbps'lik 10BaseT'nin on katı hızdadır; yerini bugün Gigabit almıştır.

## Fiber Optik

Veriyi cam lif içinden **ışıkla** gönderen kablo. Elektrik taşımadığı için çevredeki motor veya güç hatlarından etkilenmez ve kilometrelerce gider. **Single-Mode** uzak mesafeler, **Multi-Mode** bina içi bağlantılar içindir.

## Fiziksel Katman (Physical Layer)

OSI'nin en altındaki **1. katman**. Sıfır ve birleri kabloya elektrik, fibere ışık, havaya radyo dalgası olarak bırakır. Konnektörün şekli de voltaj değeri de burada belirlenir.

## Frame (Çerçeve)

2. katmanda yola çıkan verinin adı. Paketin önüne kaynak ve hedef MAC adresi, arkasına hata kontrolü (FCS) eklenmiş hâlidir. Yalnızca yerel ağda geçerlidir; her router'da sökülüp yeniden yazılır.

## FCS (Frame Check Sequence)

Frame'in sonuna eklenen kontrol değeri. Gönderen hesaplayıp yazar (CRC), alan yeniden hesaplar; iki sonuç tutmazsa frame yolda bozulmuştur ve çöpe atılır.

## FTP (File Transfer Protocol)

Dosya göndermek ve almak için yazılmış eski protokol (RFC 959). Komutlar bir bağlantıdan, dosyanın kendisi başka bir bağlantıdan akar. Şifreleme yoktur. **Port:** TCP 21 (Kontrol) / TCP 20 (Data).

## SMTP (Simple Mail Transfer Protocol)

E-postayı gönderen protokol: mesajı sizden posta sunucusuna, oradan da alıcının sunucusuna taşır. Gelen kutusunu okumak onun işi değildir. **Port:** TCP 25 (sunucular arası) / TCP 587 (kullanıcıdan sunucuya).

## HTTP (HyperText Transfer Protocol)

Tarayıcının web sunucusundan sayfa istemek için konuştuğu dil. Veri **açık** gider, yolda duran biri okuyabilir. **Port:** TCP 80.

## HTTPS (HTTP Secure)

HTTP'nin TLS zırhı giymiş hâli. Araya giren biri hangi siteye bağlandığınızı görebilir ama sayfanın içeriğini ve şifrenizi okuyamaz. **Port:** TCP 443 (HTTP/3'te UDP 443).

## QUIC

HTTP/3'ün altında çalışan taşıma protokolü. UDP üzerinde çalışır ama kaybolan veriyi yeniden gönderir. Şifreleme içinde geldiği için bağlantı daha hızlı kurulur.

## TLS (Transport Layer Security)

İki uç arasındaki veriyi şifreleyen güvenlik katmanı. Karşıdakinin kimliğini sertifikayla doğrular, sonra trafiği okunmaz hâle getirir. HTTPS'teki "S" bundan gelir. Eski adı SSL'dir; SSL artık güvenli sayılmaz ama isim hâlâ kullanılır.

## Güvenlik Duvarı (Firewall)

Ağın kapısındaki güvenlik görevlisi. Gelen ve giden her paketi kurallarla karşılaştırır, uymayanı geçirmez. Ayrı bir cihaz da olabilir, Windows'taki gibi bir yazılım da.

## Goodput

İndirdiğiniz dosyanın gerçekten ilerleme hızı. Hattaki trafikten başlıkları ve yeniden gönderilen parçaları çıkarınca geriye bu **işe yarayan** kısım kalır.

## Loopback Address

Cihazın kendisine verdiği adres: IPv4'te 127.0.0.1, IPv6'da ::1/128. Buraya giden paket ağ kartından dışarı çıkmaz. `ping 127.0.0.1` cevap veriyorsa TCP/IP yazılımı çalışıyor demektir.

## Handshake

İki cihazın veri göndermeden önce anlaştığı kısa mesajlaşma. En bilineni TCP'nin üç adımıdır: SYN ("konuşalım mı?") → SYN-ACK ("olur, sen hazır mısın?") → ACK ("hazırım").

## Host

Ağda IP adresi taşıyan her cihaz: telefon, bilgisayar, sunucu, akıllı televizyon.

## Hexadecimal (Onaltılık)

16 tabanlı yazım: 0–9'dan sonra A, B, C, D, E, F gelir. Bir karakter 4 bite (1 nibble) denk düştüğü için uzun binary sayıları kısaltır. MAC ve IPv6 adreslerinde, ayrıca renk kodlarında görürsünüz.

## Hub

Gelen sinyali hiç düşünmeden **diğer bütün portlara** kopyalayan **1. katman** kutusu; aslında çok portlu bir repeater'dır. Herkes herkesin trafiğini gördüğü ve sık çarpışma olduğu için yerini **switch**'e bıraktı.

## IEEE (Institute of Electrical and Electronics Engineers)

Elektrik ve elektronik mühendislerinin kurduğu uluslararası meslek kuruluşu. Farklı markaların cihazları birbiriyle anlaşabilsin diye standart yazar: 802.3 Ethernet'i, 802.11 Wi-Fi'yi tarif eder.

## ICMP (Internet Control Message Protocol)

IP'nin haber servisi: "hedefe ulaşılamadı", "süre doldu" gibi mesajları taşır. `ping` (Echo Request/Reply) ve `traceroute` (Time Exceeded) ona dayanır. Portu yoktur; IP paketinin içinde **1** numaralı protokol olarak gider.

## ICMPv6

ICMP'nin IPv6 sürümü. Hata mesajlarını ve ping'i taşır, komşu cihazları bulma (NDP) işi de onun üzerinden yürür. Bu yüzden firewall'da tamamen kapatılmamalıdır.

## Ping

"Orada mısın?" sorusu. Hedefe küçük bir ICMP mesajı yollar, cevabın kaç milisaniyede geldiğini gösterir. Cevap yoksa cihaz her zaman kapalı demek değildir; firewall ping'i engelliyor olabilir.

## Traceroute

Hedefe giderken geçilen router'ları sırayla listeleyen komut; sorunun yolun neresinde başladığını bulmaya yarar. TTL değerini 1'den başlatıp birer birer artırarak çalışır. Windows'taki adı `tracert`'tir.

## Internet

Dünyadaki ağların birbirine bağlanmasıyla oluşan dev ağ. Tek bir sahibi yoktur; herkes TCP/IP konuştuğu için farklı marka ve sistemler anlaşabilir.

## ISP (Internet Service Provider — ISS)

Evinize veya iş yerinize interneti satan şirket (Türk Telekom, Superonline gibi). Küçüğü büyüğünden hizmet alır: Tier 3 (yerel) → Tier 2 (bölgesel) → Tier 1 (küresel omurga).

## IXP (Internet Exchange Point)

Operatörlerin trafiği birbirine doğrudan verdiği buluşma noktası (İstanbul'da TR-IX, Frankfurt'ta DE-CIX). İki yerel operatör arasındaki veri yurt dışını dolaşmaz; hem daha hızlı hem daha ucuz olur.

## Hybrid Cloud (Hibrit Bulut)

İşin bir kısmını kendi sunucu odasında (On-Premise), bir kısmını kiralık bulutta (Public Cloud) yürütme. İki taraf birbirine bağlıdır ve tek sistem gibi kullanılır.

## Region (Bölge)

AWS, Azure, GCP gibi sağlayıcıların sunucu açarken size sorduğu coğrafi konum (örneğin Frankfurt). İçinde birbirinden ayrı veri merkezleri (Availability Zone) bulunur; kullanıcıya yakın olanı seçmek gecikmeyi azaltır.

## IP Adresi

Cihazın ağdaki adresi; paketin kime gideceği ona bakılarak bulunur. İki türü kullanılır: **IPv4** (32 bit, örn: `192.168.1.1`) ve **IPv6** (128 bit, örn: `2001:db8::1`). Aynı ağda iki cihaz aynı adresi alamaz.

## IP (Internet Protocol)

Paketin üzerine "kimden, kime" yazan **Ağ katmanı** protokolü (RFC 791). Büyük paketleri gerekirse böler (fragmentation). Teslimi garanti etmez; kaybolanı fark etmek TCP'nin, şifrelemek IPsec'in işidir.

## IPv6

IPv4 adresleri yetmediği için geliştirilen yeni sürüm. Adres 128 bite çıkar ve hexadecimal yazılır; sayı o kadar büyüktür ki her cihaza ayrı bir genel adres verilebilir.

## NDP (Neighbor Discovery Protocol)

ARP'ın IPv6'daki karşılığı: "bu IPv6 adresi kimde, MAC adresin ne?" sorusunu sorar. Ağdaki router'ı bulmak da onun işidir. Mesajları ICMPv6 ile gider.

## Link-Local Adres

Yalnızca bağlı olunan ağda geçerli olan, router'dan öteye gitmeyen adres. IPv6'da `fe80::/10` aralığındadır ve her arayüzde bulunur. IPv4'teki karşılığı `169.254.0.0/16`'dır (APIPA).

## ULA (Unique Local Address)

IPv6'nın özel adresleri: `fc00::/7`, uygulamada `fd` ile başlar. Kurum içinde kullanılır, internette geçmez.

## Private IP Adresleri

Ev ve şirket içinde herkesin serbestçe kullandığı, internette geçmeyen adresler (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. Dışarı çıkarken NAT bunları genel adrese çevirir.

## Public IP Adresleri

İnternette geçerli olan, dünyada tek bir yere ait adresler. IANA bölge kuruluşlarına (RIPE NCC, ARIN gibi RIR'lar), onlar da ISP'lere dağıtır. IANA'nın elindeki boş IPv4 blokları 2011'de bitti; çözüm IPv6'dır.

## IANA / RIR

IP adreslerini dağıtan kuruluşlar. IANA dünya genelindeki havuzu yönetir ve büyük blokları beş bölge kuruluşuna (RIR) verir. Türkiye, Avrupa'nın da bağlı olduğu RIPE NCC bölgesindedir.

## İstemci (Client)

İsteyen taraf. Tarayıcınız bir sayfa istediğinde istemci odur, sayfayı veren bilgisayar da sunucudur.

## Enkapsülasyon (Encapsulation / Kapsülleme)

Verinin aşağı inerken kat kat zarflanması. Uygulama verisine TCP başlığı, sonra IP başlığı eklenir ve paket oluşur; en dışa Ethernet başlığı gelince frame olur. Her katman yalnızca kendi zarfını yazar.

## Katman (Layer)

Ağ işini parçalara bölen basamaklardan her biri. Bir katman altındakinin nasıl çalıştığını bilmek zorunda değildir: Wi-Fi'den kabloya geçtiğinizde tarayıcınızın değişmemesi bundandır. OSI'de 7, TCP/IP'de 4 katman vardır.

## Latency (Gecikme)

Paketin yola çıkmasıyla varması arasında geçen zaman; milisaniye (ms) ile ölçülür. Oyunda "ping yüksek" denince şikâyet edilen şey gidiş dönüş gecikmesidir.

## Load Balancing (Yük Dengeleme)

Gelen istekleri tek sunucuya yığmak yerine birkaçına paylaştırma; marketteki ikinci kasanın açılması gibi. Sunuculardan biri çökerse istekler diğerlerine gider.

## Jitter (Gecikme Değişkenliği)

Gecikmenin sabit kalmaması: bir paket 20 ms'de, sonraki 80 ms'de gelir. Dosya indirirken fark edilmez, ama görüntülü görüşmede ses kesik kesik gelir.

## LAN (Local Area Network)

Ev, ofis, okul gibi tek bir yerdeki cihazların ağı. Mesafe kısa olduğu için hızlıdır ve gecikmesi azdır.

## MAC Adresi (Media Access Control Address)

Ağ kartına üretilirken yazılan **48 bitlik** kimlik numarası: `AA:BB:CC:DD:EE:FF`. İlk yarısı üreticiyi (**OUI**), ikinci yarısı o karta verilen numarayı gösterir. Telefonlar gizlilik için Wi-Fi'de rastgele bir MAC de kullanabilir.

## MAC (Media Access Control)

2. katmanın alt yarısı. Hattı kimin ne zaman kullanacağını düzenler, frame'e donanım adreslerini yazar ve frame'in bozulup bozulmadığını denetler.

## NIC (Network Interface Card)

Cihazı ağa bağlayan donanım, yani ağ kartı. Kablolu da olabilir, Wi-Fi da; MAC adresi ona aittir. Dizüstünüzde ikisi birden varsa iki ayrı NIC ve iki ayrı MAC adresi vardır.

## Modem (Modulator-Demodulator)

Evdeki dijital veriyi telefon veya kablo TV hattının taşıyabileceği sinyale, gelen sinyali de yeniden veriye çevirir. Adı bu iki işten gelir. Evdeki kutu çoğunlukla modem, router ve Access Point'i bir arada barındırır.

## ONT (Optical Network Terminal)

Eve gelen fiber hattın bağlandığı cihaz. Işık sinyalini Ethernet'e çevirir; bazen ayrı bir kutudur, bazen modemle aynı kutudadır.

## MPLS (Multiprotocol Label Switching)

Pakete ağın girişinde küçük bir etiket yapıştırılır; aradaki router'lar IP adresine değil bu etikete bakar. Operatörler böylece trafiğin hangi yoldan ve hangi öncelikle gideceğini baştan belirler.

## Multicast

Bir göndericiden seçili bir gruba iletim (1→grup). Gruba katılmayan cihazlar rahatsız edilmez; broadcast'ten farkı budur. Kaynak tek paket yollar, router'lar gerektiği yerde çoğaltır; IPTV buna örnektir.

## Unicast

Bir cihazdan tek bir cihaza iletim (1→1). Web'de gezmek, SSH ile bağlanmak, dosya kopyalamak hep böyledir; günlük trafiğin neredeyse tamamı unicast'tir.

## Anycast

Dünyanın farklı yerlerindeki sunucuların aynı IP'yi kullanması. Adres tektir ama paket yönlendirme (BGP) açısından en yakın olana gider. `8.8.8.8` (Google DNS) ve CDN'ler böyle çalışır.

## NAT (Network Address Translation)

Router'ın, paketin üzerindeki özel adresi silip yerine genel adresi yazması; cevap gelince de tersini yapması. Evdeki on cihazın internete tek bir adresle çıkabilmesi bundandır.

## Native VLAN

Trunk hattında etiketsiz gelen frame'lerin sayılacağı VLAN. Cisco'da ayar yapılmamışsa **VLAN 1**'dir. Kullanılmayan bir VLAN'a taşımak, VLAN atlama saldırılarına karşı önerilir.

## OSI (Open Systems Interconnection)

Ağ iletişimini 7 katmana ayırarak anlatan model. ISO ve ITU-T, farklı markaların cihazları anlaşabilsin diye hazırladı. Bugün daha çok öğrenirken ve arıza ararken ("sorun hangi katmanda?") kullanılır.

## OSPF (Open Shortest Path First)

Kurum içi ağlarda en çok tercih edilen açık yönlendirme protokolü (RFC 2328). Router'lar bilgi paylaşarak ağın haritasını çıkarır, sonra Dijkstra algoritmasıyla en düşük maliyetli yolu bulur. Maliyet bant genişliğine göre hesaplanır: hızlı hat, ucuz yol.

## EIGRP (Enhanced Interior Gateway Routing Protocol)

Cisco'nun geliştirdiği kurum içi yönlendirme protokolü. En iyi yolu varsayılan olarak bant genişliği ve gecikmeye göre seçer. Daha çok Cisco cihazlı ağlarda görülür.

## OUI (Organizationally Unique Identifier)

MAC adresinin ilk 3 byte'ı (24 bit). Her üretici bu kodu IEEE'den alır; bu sayede MAC adresine bakarak kartı kimin ürettiği bulunabilir.

## Octal (Sekizlik)

8 tabanlı yazım; 8 ve 9 rakamları yoktur. Bir rakam 3 bite denk gelir. Ağda değil, Linux dosya izinlerinde karşınıza çıkar (`chmod 755`).

## Paket (Packet)

**3. katmanda** dolaşan veri parçası. Önünde "kimden, kime" yazan başlık, arkasında asıl yük (payload) vardır. Büyük bir dosya yola binlerce paket hâlinde çıkar.

## Paket Kaybı (Packet Loss)

Yola çıkan paketlerin bir kısmının varamaması; yüzdeyle söylenir. Çoğunlukla tıkanan hat, zayıf Wi-Fi sinyali veya bozuk kablodan olur. TCP eksikleri yeniden ister, UDP'de kayıp olarak kalır.

## Paket Anahtarlama (Packet Switching)

Veriyi parçalayıp her parçayı ayrı ayrı yola çıkarma. Hat tek bir görüşmeye ayrılmaz, herkesin paketleri aynı yolu sırayla kullanır. İnternet bu fikir üzerine kuruludur.

## PAT (Port Address Translation / NAT Overload)

Evlerdeki NAT'ın asıl adı. Herkes aynı genel IP ile çıkar, router kimin kim olduğunu **port numarasından** ayırt eder (`203.0.113.44:50001` gibi). IPv4 adreslerinin bu kadar uzun dayanmasını büyük ölçüde ona borçluyuz.

## CGNAT (Carrier-Grade NAT)

NAT'ın operatör tarafında yapılanı: birçok abone aynı genel IP adresini paylaşır. Bu iş için `100.64.0.0/10` aralığı ayrılmıştır. CGNAT arkasındaysanız modemde port yönlendirmek tek başına işe yaramaz.

## PDU (Protocol Data Unit)

Aynı verinin her katmandaki adı: Veri (Katman 7), Segment (Katman 4), Paket (Katman 3), Frame (Katman 2), Bit (Katman 1).

## Port

Bilgisayardaki doğru uygulamayı gösteren kapı numarası. IP binayı bulur, port daireyi: web için 80, SSH için 22 gibi. 0 ile 65535 arasında değer alır.

## Port Yönlendirme (Port Forwarding)

Router'a "dışarıdan şu porta gelen olursa içerideki şu cihaza gönder" demektir. Evdeki kamera veya oyun sunucusuna dışarıdan ulaşmak için modem ayarlarından yapılır.

## Proxy (Vekil Sunucu)

Sizin adınıza gidip sayfayı getiren aracı. Site sizi değil onu görür. Okul ve iş yerlerinde içerik süzmek, sık açılan sayfaları saklayıp hızlandırmak için kullanılır.

## Protokol (Protocol)

İki cihazın anlaşmak için uyduğu kurallar: kim önce konuşur, mesaj nasıl yazılır, hata olursa ne yapılır. İki insanın ortak bir dil konuşması gibidir. TCP, IP ve HTTP birer protokoldür.

## Root Bridge

STP'de bütün switch'lerin yolunu kendisine göre hesapladığı merkez switch. Seçimi en küçük Bridge ID kazanır; öncelik değeri düşürülerek istenen switch seçtirilebilir.

## Router (Yönlendirici)

Farklı ağları birleştiren **Layer 3** cihaz. Paketin hedef IP'sine bakar, tablosundaki en uygun yolu seçer ve bir sonraki durağa yollar.

## RIP (Routing Information Protocol)

İlk yönlendirme protokollerinden biri. Yolları yalnızca atlama sayısıyla ölçer, hattın hızına bakmaz; 15 atlamadan uzağı göremez. Tablosunu 30 saniyede bir komşularına yollar. Yerini büyük ölçüde OSPF aldı.

## Yönlendirme (Routing)

Paketi bir ağdan diğerine, hedefine doğru adım adım ilerletme işi. Her router yalnızca bir sonraki durağı seçer.

## Routing Table (Yönlendirme Tablosu)

Router'ın yol tarifi defteri: her satırda bir hedef ağ ve oraya gitmek için çıkılacak kapı yazar. Birden fazla satır uyarsa prefix'i en uzun olan seçilir. Bilgisayarınızın da küçük bir tablosu vardır.

## Statik ve Dinamik Routing

Statikte yolları yönetici elle yazar: küçük ağda basit ve nettir, ama hat koparsa biri düzeltene kadar bekler. Dinamikte router'lar yolları RIP, OSPF veya BGP ile birbirinden öğrenir ve arızada kendiliğinden başka yola geçer.

## Sequencing (Sıralama)

Parçalara numara verme. Segmentler farklı sırayla gelse bile TCP numaralara bakıp hepsini yerine koyar, eksik numarayı da fark eder.

## Subnetting (Alt Ağlara Bölme)

Elinizdeki ağı parçalara ayırma. Host kısmından birkaç bit ödünç alınır ve alt ağın numarası olarak kullanılır. Her parça ihtiyacı kadar adres alır, broadcast da kendi parçasının içinde kalır.

## Supernetting (Route Summarization)

Yan yana duran küçük ağları tek bir büyük ağ gibi duyurma: dört tane `/24` yerine bir `/22`. Router'ların tablosu kısalır, arama hızlanır.

## SLAAC (Stateless Address Autoconfiguration)

IPv6'da cihazın adresini kendi kendine kurması. Router adresin ilk yarısını, yani ağ kısmını duyurur (RA), cihaz kalan 64 biti kendisi tamamlar. DHCP sunucusu gerekmez; alt ağların `/64` olması da bu yüzdendir.

## SSID (Service Set Identifier)

Wi-Fi listesinde gördüğünüz ağ adı.

## STP (Spanning Tree Protocol)

Switch'ler arasında yedek kablo varsa bir frame'in sonsuza dek dönmesini önleyen **Layer 2** protokolü (IEEE 802.1D). Fazla yolu kapalı tutar, asıl yol kopunca onu açar.

> ⚠️ **Karıştırmayın:** Kablolar konusundaki **STP (Shielded Twisted Pair)** aynı harflerle yazılır ama bambaşka bir şeydir: zırhlı bakır kablo.

## RSTP (Rapid Spanning Tree Protocol)

STP'nin hızlı sürümü (IEEE 802.1w). Switch'ler süre dolmasını beklemek yerine karşılıklı anlaşarak (proposal/agreement) portu açar; 30–50 saniyelik kesinti birkaç saniyeye, çoğu zaman daha da altına iner.

## SD-WAN (Software-Defined WAN)

Şubenin elindeki bütün hatları (MPLS, LTE, fiber) tek bir yazılımla yöneten çözüm. O an hangi hat daha iyi durumdaysa trafiği oradan gönderir.

## Sunucu (Server)

Veren taraf. İstemcilerin isteklerine cevap veren program ya da o programın çalıştığı bilgisayardır: web sunucusu, veritabanı sunucusu gibi.

## Switch

Yerel ağın dağıtım noktası (**Layer 2**). Cihazların MAC adreslerini portlarıyla birlikte tablosuna yazar ve gelen frame'i yalnızca hedefin bağlı olduğu porta verir; adresi henüz tanımıyorsa geldiği port dışındaki bütün portlara gönderir.

## Layer 3 Switch

Switch'in hızıyla router'ın yönlendirme yeteneğini aynı kutuda birleştiren cihaz. Şirketlerde VLAN'lar arasındaki trafiği, ayrı bir router'a uğratmadan kendisi yönlendirir.

## Router-on-a-Stick

VLAN'lar arasındaki trafiği tek kabloyla router'a taşıma yöntemi. Kablo trunk olarak çalışır, router'da her VLAN için ayrı bir alt arayüz açılır.

## TCP (Transmission Control Protocol)

Verinin eksiksiz ve sırayla varmasını sağlayan taşıma katmanı protokolü. Önce üç adımda bağlantı kurar (3-way handshake), gelen her parçayı onaylatır, cevapsız kalanı yeniden gönderir. Web, e-posta ve dosya aktarımı bu **güvenilirliğe** dayanır.

## TCP/IP Modeli

İnternetin gerçekte kullandığı 4 katmanlı model: Uygulama, Taşıma, İnternet, Ağ Erişimi. OSI'nin üstteki üç katmanı (5, 6, 7) burada tek "Uygulama" katmanına, alttaki ikisi de "Ağ Erişimi"ne karşılık gelir.

## SSH (Secure Shell)

Uzaktaki bir sunucunun komut satırını **şifreli** olarak önünüze getirir. Telnet'in güvenli halefidir. **Port:** TCP 22.

## Telnet

Uzak cihaza komut satırıyla bağlanmanın eski yolu. Şifreniz dahil her şey ağda **düz yazı** olarak geçer, bu yüzden yerini SSH almıştır. **Port:** TCP 23.

## TFTP (Trivial File Transfer Protocol)

Dosyayı alır veya gönderir, başka bir şey yapmaz: kullanıcı girişi ve klasör listesi yoktur. Küçük olduğu için switch ve IP telefonlara yazılım yüklerken işe yarar. **Port:** UDP 69.

## Ağ Topolojisi

Cihazların birbirine hangi şekilde bağlandığı: Bus (veri yolu), Star (yıldız), Ring (halka), Mesh (örgü) veya bunların karışımı (Hibrit). Seçilen şekil, bir kablo koptuğunda kimin etkileneceğini ve ne kadar kablo gerektiğini belirler.

## Trunk Port

Birçok VLAN'ın trafiğini tek kablodan geçiren switch portu. Hangi frame hangi VLAN'a ait karışmasın diye üzerine 802.1Q etiketi konur. Genellikle iki switch'in arasında veya switch ile router arasında bulunur.

## 802.1Q

Frame'in içine "ben şu VLAN'a aitim" etiketini yazan IEEE standardı. 4 byte'lık etikette 12 bitlik bir VLAN numarası bulunur. Trunk hattının iki ucu, trafiği bu etikete bakarak ayırır.

## TTL (Time to Live)

Paketin üzerindeki geri sayım. Her router sayıyı bir azaltır, sıfırlayan router paketi çöpe atar. Böylece yolunu şaşıran bir paket ağda sonsuza dek dolaşmaz.

## UDP (User Datagram Protocol)

Bağlantı kurmadan, onay beklemeden gönderen hafif taşıma protokolü (RFC 768). Kaybolan veri geri gelmez ama beklemek de yoktur; canlı görüşme, oyun ve DNS sorguları bu yüzden onu seçer.

## UTP (Unshielded Twisted Pair)

Bildiğimiz ağ kablosu: ikişer ikişer bükülmüş sekiz tel, çevresinde zırh yok. Bükümler paraziti azaltır. Ucuz ve esnek olduğu için en çok kullanılan kablodur.

## Varsayılan Rota (Default Route)

Tabloda hedefe uyan başka satır yoksa kullanılan yol: `0.0.0.0/0`. Evdeki router'da bu satır ISP'yi gösterir.

## Veri Bağlantı Katmanı (Data Link Layer)

OSI'nin **2. katmanı**; aynı hat üzerindeki iki komşu cihazın anlaşmasını sağlar. Veriyi frame hâline getirir, MAC adreslerini yazar, bozulan frame'i yakalar. İki yarısı vardır: hatta erişimi düzenleyen **MAC** ve üst katmanla konuşan **LLC**.

## VLAN (Virtual LAN)

Tek bir switch'i birkaç ayrı switch gibi kullanma. Aynı cihaza takılı muhasebe ve misafir bilgisayarları birbirini görmez; farklı kattaki iki muhasebe bilgisayarı ise aynı ağda olabilir. Aralarında geçiş için router gerekir.

## VPC (Virtual Private Cloud)

AWS veya Azure gibi bir bulutun içinde size ayrılan, başkalarına kapalı ağ. IP aralığını, alt ağları ve çıkış kapılarını siz belirlersiniz; kendi veri merkezinizi kurmak gibidir, tek farkla: kablo çekmezsiniz.

## WAN (Wide Area Network)

Uzak yerlerdeki ağları birleştiren büyük ağ: İstanbul'daki merkez ile Ankara'daki şube gibi. En büyük örneği internettir.

## VPN (Virtual Private Network)

İnternetin içinden geçen şifreli tünel. Evden şirket ağına bağlanmak Remote Access, iki ofisi birbirine bağlamak Site-to-Site olarak adlandırılır.

## Wi-Fi

IEEE 802.11 standardına uyan kablosuz yerel ağ. İsim bir kısaltma değildir; Wi-Fi Alliance'ın markasıdır ve "Wireless Fidelity" sonradan yakıştırılmıştır. Sürümleri: **Wi-Fi 4** (802.11n), **Wi-Fi 5** (802.11ac), **Wi-Fi 6/6E** (802.11ax), **Wi-Fi 7** (802.11be).

## WPA2 / WPA3 (Wi-Fi Protected Access)

Wi-Fi'de havadan giden veriyi şifreleyen standartlar. Modem ayarında WPA3 varsa onu, yoksa WPA2'yi seçin. WEP ve ilk WPA kırıldığı için kullanılmamalıdır.

## Wildcard Mask (Ters Maske)

Subnet mask'in ters çevrilmişi: 1 olan bitler 0, 0 olanlar 1 olur. `255.255.255.0`'ın tersi `0.0.0.255`'tir. Burada 0 "bu bit aynı olmalı", 1 "fark etmez" demektir. ACL ve OSPF ayarlarında yazılır.

## WWW (World Wide Web)

Tarayıcıyla gezdiğimiz, birbirine bağlantılarla bağlı sayfaların tümü; HTTP ile çalışır. İnternetin kendisi değildir, üzerinde çalışan servislerden biridir. E-posta ve VPN de interneti kullanır ama web'in parçası değildir.
