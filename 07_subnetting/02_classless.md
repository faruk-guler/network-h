# 😄 Classless (Sınıfsız) Ağ Mimarisi

Modern yöntemdir. Sabit sınıf mantığını kaldırır ve IP adreslerini ihtiyaca göre böler. Yani kaç IP gerekiyorsa o kadar verilir (/24, /23 gibi). Örneğin 510 IP gerekiyorsa tam ona uygun bir blok verilir, ne fazla ne eksik olur. Bu yüzden IP israfını büyük ölçüde önler.
> Bir şirket 900 IP istiyor. CIDR ile tam ihtiyaca uygun /22 bloğu (1022 IP) verilir. Sadece ~120 IP boşta kalır, geri kalan tüm adresler verimli kullanılır.

## 🥺 Classful (Eski Yöntem)

IP adreslerini A, B, C gibi sabit gruplara ayıran eski sistemdir. Yani ağlar “hazır paketler” halinde gelir. Örneğin 500 IP’ye ihtiyacın olsa bile sana ya çok küçük ya da çok büyük bir blok verilir (mesela 65.000 IP’lik Class B gibi), bu yüzden IP adresleri boşa harcanır.
> Bir şirketin 900 IP'ye ihtiyacı var. Class C (254 IP) yetmez, mecburen Class B (65.000 IP) almak zorunda kalır. Kullanılan 900 IP dışında ~64.600 IP adresi çöpe gider. Gereksiz broadcast trafiği olur ve router'larda CPU yükü artar.
---

## 💊 CIDR (Classless Inter-Domain Routing)
IP adreslerini sınıfsız (class A/B/C'ye bakmadan) bölme yöntemidir. Subnet mask'ı `/24` gibi kısa yazma biçimi de bu yöntemle yaygınlaşmıştır; bu yazıma prefix gösterimi veya CIDR gösterimi denir. 1993 yılında tanıtılmıştır. IP adreslerini ve ağları verimli bir şekilde "bölmek", Routing tabloları küçültmek için kullanılır. Aslında ISP’lerin (internet servis sağlayıcıların), bir firma ya da ev kullanıcısı için bir adres ayırmak için kullandıkları yöntem de budur.
> 💡 CIDR: IP adresinin sonuna eklenen bir eğik çizgi ve sayı ile gösterilir. [/*]
Bu sayı, ağın kaç bitlik kısmının ağ adresi olduğunu ve bit’lerin soldan sağa kaç tanesinin (1) olduğunu gösterir.
```
Örnek:
10.5.83.0/24 Buradaki "/24" IP adresinin ilk 24 biti Ağ, kalan 8 biti ise Hostlar için kullanılır.

|CIDR  |Binary                                 |Decimal                       |Usable Host
/8  => 11111111.00000000.00000000.00000000 --> 255.0.0.0
...
/21 => 11111111.11111111.11111000.00000000 --> 255.255.248.0                   32-21 = 11 (2¹¹ = 2048) -2 = 2046
...
/24 => 11111111.11111111.11111111.00000000 --> 255.255.255.0
/25 => 11111111.11111111.11111111.10000000 --> 255.255.255.128
/26 => 11111111.11111111.11111111.11000000 --> 255.255.255.192                 32-26 = 6 (2⁶ = 64) - 2 = 62
...
...
/32 => 11111111.11111111.11111111.11111111 --> 255.255.255.255
```

> 💡 `1` bitleri **network**'ü, `0` bitleri **host**'ları temsil eder.

> 💡 `/32` toplam IP = 1 (tek bir host adresi — loopback veya statik rota için kullanılır).
> 💡 **Prefix**: IP adresinin ağ kısmını belirten bit sayısıdır. Örnek: `/18`
> 
> 💡 Geleneksel ağlarda cihazlara IP atanabilen en küçük subnet /30'dur (Toplam IP = 4, Broadcast ve Network çıkarılınca kalan = 2). Ancak modern router bağlantılarında (noktadan noktaya) /31 de kullanılabilir (Bkz: RFC 3021)
>
> 💡 CIDR'de / sonraki sayı ağ(network) bitini gösterir. 32'den çıkarılan kısım host bit adedini verir ve kullanılabilir host sayısı 2ⁿ − 2 formülüyle hesaplanır.
>
> 💡 Ağda 2 adres kullanılmaz, birisi network address (ağın kendisi), diğeri broadcast address (tüm cihaza gönderim) olduğu için toplamdan çıkarılır.

### 🤝🏻Şirkette 1500 IP adresine ihtiyacım var?

```
1500 + 2 (Network ve Broadcast) = 1502

2¹⁰ = 1024   ❌ Yetmez
2¹¹ = 2048   ✅ Yeter (2048 ≥ 1502)
→ Host için 11 bit lazım!

CIDR: 32 - 11 = 21
✅ Sonuç: /21
```
> 💡 1500 Hostluk bir network ayarlamak isterseniz 1'leri sola kaydırarak yer açmanız gerekir.

## 🖧 VLSM (Variable Length Subnet Masking)

Değişken Uzunluklu Alt Ağ Maskesi anlamına gelir. Aynı ağ bloğu içinde farklı boyutlarda subnetler oluşturmanıza olanak tanıyan tekniktir. VLSM, CIDR'den daha eskidir (RFC 1009, 1987); CIDR aynı esnek maske fikrini 1993'te internet geneline taşımıştır. Her alt ağa ihtiyacı kadar yer ayrıldığı için IP israfı azalır.
```
📌 Elimizdeki ağ: 192.168.10.0/24  →  254 kullanılabilir IP

192.168.10.0    → ağ adresi   ❌
192.168.10.1
192.168.10.2
192.168.10.3
...              →  254 cihaz tek odada, duvarsız, bölümsüz
192.168.10.254
192.168.10.255  → broadcast   ❌

VLSM ile içini böl:
───────────────────────
        ↓
192.168.10.0/24
│
├── 192.168.10.0/25    → Yazılım   → 126 IP  (ihtiyaç: 100)
├── 192.168.10.128/26  → Satış     →  62 IP  (ihtiyaç:  50)
├── 192.168.10.192/27  → Muhasebe  →  30 IP  (ihtiyaç:  25)
├── 192.168.10.224/28  → Sunucular →  14 IP  (ihtiyaç:  10)
└── 192.168.10.240/29  → Müdürlük  →   6 IP  (ihtiyaç:   5)
```

> 💡 **Kural:** En büyük ağdan başlayın, küçüğe doğru yerleştirin. Bir blok istediği yerden başlayamaz: 128 adreslik `/25` yalnızca `.0` veya `.128`'den başlar. İlk sıraya 8 adreslik Müdürlük ağını koysaydık Yazılım `.8`'den başlayamaz, `.128`'e atlardı ve arada boşluk kalırdı.
>
> 💡 Aynı ağ içinde; örneğin hem 2 kişilik hem de 50 vb. kişilik odalar (alt ağlar) oluşturmanıza izin verir.
>
> ⚠️ **Dikkat:** `192.168.10.248 – 192.168.10.255` aralığı (8 IP, /29 bloğu) bu bölümlemede atanmamış olarak kalır. Çünkü beş bölümün toplamı 248 adres ediyor (128 + 64 + 32 + 16 + 8), geriye 8 adres kalıyor. Bu blok ilerleyen dönemde yeni bir departman veya router-arası (P2P) bağlantı için kullanılabilir.

## Hesap Araçları
- IP Calculator https://jodies.de/ipcalc
