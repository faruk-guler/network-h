# 🔌 Ağ Kabloları ve Bağlantı Temelleri

Ağ cihazlarının birbiriyle konuşabilmesi için fiziksel bir yola (ortama) ihtiyacı vardır. Kablosuz ağlar (Wi-Fi) çok yaygınlaşmış olsa da, kararlı ve yüksek hızlı altyapılar için **fiziksel kablolar** vazgeçilmezdir. 

Günümüzde ağ dünyasında iki temel kablo türü kullanılır: **Bakır (Twisted Pair) kablolar** ve **Fiber Optik kablolar**. Bu bölümde, temel bir ağ kurarken karşılaşacağınız kablo türlerini ve hangisini nerede kullanmanız gerektiğini en yalın haliyle inceleyeceğiz.

---

## 1. Bakır Kablolar (Twisted Pair - Bükümlü Çift)

Evlerimizde ve ofislerimizde modemden bilgisayara çektiğimiz klasik "internet kablosudur". İçerisinde birbirine sarılmış bakır teller bulunur.

* **Neden kıvrımlı (Twisted)?** Tellerin birbirine sarılması, dışarıdan gelen manyetik parazitleri (elektromanyetik girişim - EMI) azaltır.
* **Soket Yapısı:** Uçlarında **RJ-45** adı verilen standart şeffaf plastik bir konnektör kullanılır.
* **Mesafe Sınırı:** Bakır kablolarla ağ verisi taşımak maksimum **100 metre** ile sınırlıdır. Daha uzunda sinyal zayıflar; bağlantı yavaşlayabilir, hata verebilir veya hiç kurulmayabilir.

### Korumalı mı, Korumasız mı? (UTP vs STP)
* **UTP (Korumasız - Unshielded):** Standart kablodur. Ev ve normal ofis kullanımı için idealdir. Esnek, ince ve uygun maliyetlidir.
* **STP (Korumalı - Shielded):** Kablonun içinde ekstra bir metal folyo veya zırh bulunur. Fabrika gibi elektrik motorlarının veya yüksek elektriksel gürültünün olduğu endüstriyel ortamlarda kullanılır.

### Hangi Kategoriyi (Cat) Seçmeliyiz?
Bakır kabloların kalitesi ve veri taşıma kapasitesi "Cat" (Kategori) olarak adlandırılır. Günümüz standartlarına göre:

* ❌ **Cat 5:** Tamamen eski teknoloji. **Cat 5e:** Eski bina altyapılarında hâlâ karşılaşılır. 1 Gbps'i 100 metreye kadar taşır, yani ev için değiştirmeye gerek yoktur; yeni kurulumlarda ise tercih edilmez.
* ✅ **Cat 6:** Günümüzde ev ve standart ofisler için en yaygın ve yeterli kablodur (100 metrede 1 Gbps, yaklaşık 55 metreye kadar 10 Gbps).
* 🚀 **Cat 6A:** **Günümüzde önerilen yeni kurulum standardıdır.** Özellikle yeni nesil Wi-Fi 7 cihazları ve yüksek hızlı (10 Gbps) yerel ağlar kuruyorsanız Cat 6A tercih edin. Şart değildir; 2,5 Gbps çoğu zaman Cat 5e ile de çalışır.
* 🏢 **Cat 7 ve Cat 8:** Ev kullanımı için değil, Veri Merkezleri (Data Center) için tasarlanmış çok kalın, esnemeyen ve pahalı özel kablolardır.

### RJ-45 Renk Sıralaması (T568B Standardı)
Ağ kablosunun ucuna şeffaf RJ-45 soketini takarken, içindeki 8 adet ince renkli tel belirli bir sıraya göre dizilmelidir. Dünya genelinde en yaygın kullanılan standart **T568B** standardıdır. Renk sıralaması soldan sağa (soketin tırnağı alttayken) şu şekildedir:

| Pin | Renk Adı | Görünüm |
| :---: | :--- | :--- |
| **1** | Turuncu-Beyaz | 🟠⚪ Çizgili |
| **2** | Turuncu | 🟠 Düz |
| **3** | Yeşil-Beyaz | 🟢⚪ Çizgili |
| **4** | Mavi | 🔵 Düz |
| **5** | Mavi-Beyaz | 🔵⚪ Çizgili |
| **6** | Yeşil | 🟢 Düz |
| **7** | Kahverengi-Beyaz | 🟤⚪ Çizgili |
| **8** | Kahverengi | 🟤 Düz |

> **T568A'da ne farklı?** Turuncu çift (pin 1-2) ile yeşil çift (pin 3-6) yer değiştirir; ilk dört sıra beyaz-yeşil, yeşil, beyaz-turuncu, mavi olur. Ancak günümüzde kurulumların büyük çoğunluğunda **T568B** kullanılır.

> 💡 **Pratik Bilgi: Düz Kablo mu, Çapraz Kablo mu?** 
> Eskiden aynı tür cihazları (Örn: Bilgisayardan bilgisayara) bağlarken tellerin yeri değiştirilerek "Çapraz (Crossover)" kablo yapılırdı. Günümüzde tüm modern cihazlardaki **Auto-MDI/X** özelliği sayesinde bu ayrım tarihe karışmıştır. Artık her yerde standart "Düz (Straight)" kablo kullanabilirsiniz; cihazlar sinyali otomatik ayarlar.

---

## 2. Fiber Optik Kablolar

Veriyi elektrik sinyalleriyle değil, **ışıkla** taşırlar. Işık darbeleri, saç teli inceliğinde, içi dolu bir cam (bazen plastik) çekirdeğin içinden gider.

* **Avantajları:** Elektromanyetik parazitlerden **hiç** etkilenmez. Hızı çok daha yüksektir ve bakır kablodaki 100 metre sınırını aşarak **kilometrelerce** uzağa veri taşıyabilir.
* **Dezavantajları:** Kurulumu zordur, hassastır (kolay kırılabilir), sonlandırması için özel cihazlar gerektirir ve maliyetlidir. Uçlarına RJ-45 takılmaz; switch/router üzerindeki yuvaya bir **SFP modülü**, modüle de **LC** gibi bir fiber konnektör takılır.

### İki Temel Fiber Türü:
1. **Çok Modlu (Multi-Mode Fiber):** Işık, kablonun içinde yansıyarak (sekerek) ilerler. Bina içi, kampüs içi gibi nispeten kısa mesafelerde kullanılır. Hız arttıkça mesafe kısalır: OM4 fiberde 10G yaklaşık 400 metre, 40G/100G ise 100–150 metre.
2. **Tek Modlu (Single-Mode Fiber):** Işık, lazer ile çok ince bir çekirdekten ip gibi dümdüz gönderilir. Şehirler arası, okyanus altı hatlar veya internet servis sağlayıcılarının (ISP) ana omurgaları gibi **çok uzun mesafeler** (10 km'den yüzlerce km'ye kadar) için kullanılır.

---

## 3. Özet: Hangi Senaryoda Ne Kullanmalıyım?

| Kurulum Senaryosu | Ne Kullanmalı? | Neden? |
| :--- | :--- | :--- |
| **Ev ve Küçük Ofisler** | **Cat 6** veya **Cat 6A** | Maliyeti düşük, kurulumu kolay, güncel cihaz hızları için fazlasıyla yeterli. |
| **Yüksek Parazitli Ortam (Fabrika)**| **Cat 6A STP** | Makinelerin yaydığı parazitten (EMI) etkilenmemesi için metal korumalı olmalı. |
| **Büyük Kampüs ve Binalar Arası** | **Fiber Optik (Single-Mode)** | 100 metre sınırını aştığı, binalar arası elektriksel topraklama farklarından etkilenmediği ve ileride hız artışına izin verdiği için. Kısa mesafede Multi-Mode da olur. |
| **Şehirler Arası Altyapı (Omurga)**| **Fiber Optik (Single-Mode)**| Sinyal kaybı çok az olduğundan kilometrelerce yüksek hızda veri taşıyabildiği için. |
