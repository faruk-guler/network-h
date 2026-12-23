# 📍🗺️ Bir Paketin Yolculuğu

> *İstanbul'daki bir kafede oturuyorsun. Telefonunu çıkarıyorsun, Instagram'ı açıyorsun ve arkadaşının fotoğrafı ekranında beliriyor. Üç saniye bile sürmedi. Ama o üç saniyede, isteğin senin adına uzun bir yol gidip geldi.*

---

## Sahne 1: Her Şey Bir "İstek" ile Başlar

Parmağın ekrana dokunduğu an, telefonundaki uygulama bir istek oluşturur:

> *"Bana şu fotoğrafı ver."*

Ama internet bu cümleyi anlamaz. İnternet yalnızca sayıları anlar — daha doğrusu, küçük küçük **paketleri.**

Uygulama bu isteği alır ve bir zarfa koyar gibi paketler. Bu zarfın üzerinde iki adres vardır:

- **Nereden geldiği:** Senin telefonunun IP adresi (Örn: `192.168.1.42`)
- **Nereye gideceği:** Instagram'ın sunucusunun IP adresi (Örn: `157.240.241.174`)

Artık paket yola çıkmaya hazır.

---

## Sahne 2: Önce Ağın Kapıcısına Uğramak — Router

Paketin ilk durağı kafenin **router'ı** (yönlendiricisi). Router bu paketi görür ve şunu sorar:

> *"Bu adres benim sorumluluğumda mı?"*

`157.240.241.174` adresi açıkça kafenin yerel ağında değil. Bu yüzden router paketi **yukarı** gönderir — kendi bağlı olduğu İnternet Servis Sağlayıcı'ya (ISP), yani Türk Telekom'a, Superonline'a ya da hangisiyse.

Göndermeden önce küçük ama önemli bir iş daha yapar: telefonunun `192.168.1.42` adresi internette geçersiz olduğu için, zarfın üzerindeki gönderen adresini kafenin public IP'siyle değiştirir. Buna **NAT** denir. Cevap döndüğünde router, paketin sana ait olduğunu kendi tablosundan bulur.

Bu adım, bir mektubun mahalle postacısından merkez postaneye iletilmesine benzer.

---

## Sahne 3: İnternet'in Omurgasında — BGP ve Tier-1 Ağlar

ISP, paketi alır ve kendi **yönlendirme tablosuna** bakar. Bu tablo şunu söyler:

> *"157.240.x.x adres bloğuna giden paketleri şu yönde ilet."*

Paket artık bir ISP'den diğerine, bir kıtadan diğerine aktarılmaya başlar. Bu büyük yolculuğu mümkün kılan protokolün adı **BGP (Border Gateway Protocol)**'dür — internetin adres rehberi gibi düşünebilirsin. Dünyadaki büyük ağ operatörleri (Tier-1 sağlayıcılar) birbirleriyle BGP konuşur ve paketin izleyeceği yol böyle belirlenir. BGP yolu seçerken önce operatörler arası anlaşmalara (politikalara), sonra kaç ağdan geçildiğine bakar; gecikmeyi ölçmez.

Bu süreçte paket fiziksel olarak nerede yol alır? Büyük ihtimalle:

- Şehrin altındaki **fiber optik kablolardan**
- Denizin dibindeki **sualtı kablolarından**
- Veri merkezlerinin **switch'lerinden**

geçer. Fiberde ışık hızının yaklaşık üçte ikisiyle, milisaniyeler içinde.

> 💡 Burada uzun yolu izliyoruz. Gerçekte fotoğraf çoğu zaman sana yakın bir **CDN** sunucusundan gelir ve bu yol çok kısalır.

---

## Sahne 4: Hedefe Varış — Instagram'ın Sunucusu

Paket sonunda Instagram'ın sunucusuna ulaşır. Ama orada da bir kapı görevlisi vardır: **Load Balancer** (Yük Dengeleyici).

Instagram'a her saniye milyonlarca istek gelir. Tek bir sunucu bunu taşıyamaz. Load Balancer bu istekleri yüzlerce, binlerce sunucu arasında dağıtır:

> *"Sen 47 numaralı sunucuya git. Sen 1203 numaralıya."*

Paket doğru sunucuya iletilir. Sunucu isteği okur, veritabanına bakar, fotoğrafı bulur.

---

## Sahne 5: Cevap Yola Çıkıyor

Fotoğraf tek parça halinde yolculuk yapmaz. Büyük bir dosyayı olduğu gibi göndermek yerine, sunucu onu **yüzlerce küçük pakete böler.** Her paketin üzerinde şunlar yazar:

- Verinin neresine ait olduğu (**sıra numarası** — sequence number)
- Nereden geldiği (sunucunun IP adresi)
- Nereye gideceği (kafenin public IP'si; router NAT tablosuna bakıp paketi senin telefonuna iletir)

Bu parçaların hepsi aynı yoldan gitmek zorunda bile değildir. Bir parça Frankfurt üzerinden, diğeri Londra üzerinden gelebilir. Önemli değil.

---

## Sahne 6: Telefonunda Birleşiyor — TCP'nin Sihri

Telefonun bu parçaları alır almaz saymaya başlar:

> *"1. parça geldi ✓, 2. parça geldi ✓, 3. parça... kayıp! Tekrar gönder."*

Bu süreci yöneten protokol **TCP (Transmission Control Protocol)**'dür. TCP şunları yapar:

- Kaybolan parçaların yeniden gönderilmesini sağlar.
- Yanlış sırayla gelenleri doğru sıraya dizer.
- Uygulamaya veriyi eksiksiz verir; bunu sağlayamazsa bağlantı hata verir.

Tüm parçalar gelip birleştiğinde, telefonun fotoğrafı ekranda gösterir.

Geçen süre: **yaklaşık 200-400 milisaniye.**

---

## Peki Ya Adres Nereden Geldi? — Kısa Bir DNS Notu

Uygulamanın `instagram.com` adını `157.240.241.174` IP adresine nasıl çevirdiğini merak edebilirsiniz. Bu işlem, paket yola çıkmadan hemen önce internetin telefon rehberi olan **DNS (Domain Name System)** tarafından milisaniyeler içinde çözülür.

---

## Büyük Resim

```
[Telefonun]
    │
    │  Wi-Fi
    ▼
[Kafenin Router'ı]
    │
    │  ISP Bağlantısı
    ▼
[İnternet Servis Sağlayıcı]
    │
    │  BGP ile Yönlendirme
    ▼
[Fiber / Sualtı Kabloları]
    │
    │  Tier-1 Ağlar
    ▼
[Instagram'ın Veri Merkezi]
    │
    │  Load Balancer
    ▼
[Doğru Sunucu]
    │
    └──── Cevap aynı yoldan (ya da farklı bir yoldan) geri döner
```
