# 🤝 TCP ve UDP — Taşıma Katmanı

IP, paketi doğru **cihaza** götürür. Ama o cihazda aynı anda tarayıcı, oyun ve mesajlaşma uygulaması çalışır. Gelen veri hangisine ait? Yolda kaybolan parçayı kim fark edecek?

Bu soruların cevabı **4. katmandadır (Taşıma)**. Burada iki protokol çalışır: **TCP** ve **UDP**.

> 💡 **Benzetme:** TCP, telefon görüşmesidir: karşı taraf açar, "alo" dersiniz, duyulmayan cümleyi tekrarlarsınız. UDP ise kartpostaldır: yazıp atarsınız, ulaşıp ulaşmadığını size kimse bildirmez.

---

## 1. Port: Doğru Uygulamayı Bulmak

**Port**, cihazın içindeki uygulamayı gösteren numaradır. IP adresi binayı, port ise daireyi bulur. Hem TCP hem UDP port kullanır. Port 16 bittir, yani **0–65535** arasında değer alır.

| Aralık | Adı | Kim kullanır? |
|:---|:---|:---|
| 0–1023 | Well-Known | Bilinen servisler (HTTP 80, HTTPS 443, DNS 53) |
| 1024–49151 | Registered | Kayıtlı uygulamalar (RDP 3389) |
| 49152–65535 | Dynamic / Ephemeral | İstemcinin geçici portları |

Bir siteye bağlandığınızda iki port birden kullanılır:

```text
Bilgisayarınız                       Web sunucusu
192.168.1.5 : 51000   ──────────►    203.0.113.10 : 443
              └─ geçici port                        └─ sabit port (HTTPS)
```

Sunucunun portu bellidir, çünkü istemcinin onu bulması gerekir. İstemcinin portunu ise işletim sistemi o an boş olanlardan seçer.

> 💡 Aynı siteyi iki sekmede açsanız bile veriler karışmaz. Her bağlantı; **kaynak IP, kaynak port, hedef IP, hedef port** ve **protokol** beşlisiyle ayırt edilir. Yeni bir bağlantı açılırsa kaynak portu farklı olur.

> 💡 Linux genellikle geçici port olarak 32768–60999 aralığını kullanır. Tablodaki aralık IANA'nın önerisidir.

---

## 2. TCP: Eksiksiz ve Sıralı Teslim

TCP, veri göndermeden önce bağlantı kurar. Sonra her byte'ın karşıya ulaştığını takip eder.

### 🤝 Bağlantı Kurma: 3-Way Handshake

```text
İstemci                                   Sunucu
   │                                         │
   │  1. SYN          seq=1000               │
   │ ──────────────────────────────────────► │  "Konuşalım mı?"
   │                                         │
   │  2. SYN-ACK      seq=5000, ack=1001     │
   │ ◄────────────────────────────────────── │  "Olur, sen de beni duyuyor musun?"
   │                                         │
   │  3. ACK          seq=1001, ack=5001     │
   │ ──────────────────────────────────────► │  "Duyuyorum."
   │                                         │
   │          ✅ Bağlantı kuruldu             │
```

- **seq (sıra numarası):** Gönderilen verinin ilk byte'ının numarası.
- **ack (onay numarası):** "Buraya kadarını aldım, sıradaki beklediğim byte bu."

İki taraf da rastgele bir başlangıç numarası seçer. Örnekte kolay okunsun diye 1000 ve 5000 kullandık. SYN, veri taşımasa da bir numara harcar; bu yüzden 1000'in cevabı 1001'dir.

> 💡 **Neden 2 değil 3 adım?** İki taraf da hem konuşabildiğinden hem duyulduğundan emin olmalıdır. İki adımda sunucu, cevabının ulaşıp ulaşmadığını bilemezdi.

### 🔢 Veri Aktarımı: Say, Onayla, Eksikse Tekrarla

TCP büyük veriyi **segment** denen parçalara böler. İstemci 100'er byte'lık üç segment göndersin ve ikincisi kaybolsun:

```text
İstemci                                   Sunucu
   │  seq=1001  (100 byte)                   │
   │ ──────────────────────────────────────► │  ✅ aldı
   │                          ack=1101       │
   │ ◄────────────────────────────────────── │  "Sıradaki 1101"
   │                                         │
   │  seq=1101  (100 byte)                   │
   │ ─────────────────── ✖ kayboldu          │
   │                                         │
   │  seq=1201  (100 byte)                   │
   │ ──────────────────────────────────────► │  ✅ aldı, ama arada boşluk var
   │                          ack=1101       │
   │ ◄────────────────────────────────────── │  "Hâlâ 1101'i bekliyorum"
   │                                         │
   │  seq=1101  (tekrar)                     │
   │ ──────────────────────────────────────► │  ✅ boşluk doldu
   │                          ack=1301       │
   │ ◄────────────────────────────────────── │  "Hepsi tamam, sıradaki 1301"
```

Gönderen, kaybı iki yoldan anlar:

1. **Süre dolar:** Beklenen onay zamanında gelmez.
2. **Aynı onay tekrar tekrar gelir:** Genellikle üç tekrar, "arada bir parça eksik" işareti sayılır ve süre dolmadan yeniden gönderilir.

> ⚠️ TCP "veri mutlaka ulaşır" demez; kablo kopuksa kimse ulaştıramaz. Garantisi şudur: uygulamaya giden veri **eksiksiz ve sıralıdır**, bu sağlanamazsa bağlantı **hata verir**.

### 🚦 Hız Ayarı: İki Ayrı Fren

TCP her segmentten sonra durup onay beklemez; birden çok segmenti arka arkaya yollar. Ne kadar yollayacağını iki sınır belirler:

| Mekanizma | Kimi korur? | Nasıl çalışır? |
|:---|:---|:---|
| **Akış kontrolü** (Flow Control) | Alıcıyı | Alıcı, boş yerini **Window** alanında bildirir: "Şu an en fazla bu kadar alabilirim." |
| **Tıkanıklık kontrolü** (Congestion Control) | Aradaki ağı | Gönderen yavaş başlar, sorun yoksa hızlanır, kayıp görürse yavaşlar. |

> 💡 **Benzetme:** Akış kontrolü bardağın taşmaması, tıkanıklık kontrolü ise borunun patlamaması içindir.

> 💡 Büyük bir indirmenin ilk anda yavaş olup sonra hızlanmasının nedenlerinden biri budur (**slow start**).

### 👋 Bağlantıyı Kapatma

Her yön ayrı kapatılır. Bu yüzden kapanış genellikle 4 adımdır:

```text
İstemci  →  FIN   →  Sunucu     "Benim gönderecek verim bitti."
İstemci  ←  ACK   ←  Sunucu     "Anladım."
İstemci  ←  FIN   ←  Sunucu     "Benim de bitti."
İstemci  →  ACK   →  Sunucu     "Tamam, görüşürüz."
```

Kapanışı iki taraf da başlatabilir. Sunucu ikinci ve üçüncü adımı tek mesajda birleştirebilir.

### 🚩 TCP Bayrakları (Flags)

| Bayrak | Anlamı |
|:---:|:---|
| **SYN** | Bağlantı başlat |
| **ACK** | Onay numarası geçerli |
| **FIN** | Gönderecek verim bitti |
| **RST** | Bağlantıyı hemen kes / bu bağlantıyı kabul etmiyorum |
| **PSH** | Veriyi bekletmeden uygulamaya ilet |
| **URG** | Acil veri var (günümüzde nadir) |

> 💡 **Arıza ipucu:** Bağlanırken hemen **"connection refused"** görüyorsanız genellikle RST gelmiştir: cihaza ulaşıldı ama o portta dinleyen uygulama yok. Uzun bekleyişten sonra **"timed out"** görüyorsanız cevap hiç gelmemiştir: firewall paketi sessizce atıyor, cihaz kapalı ya da yol kopuk olabilir.

---

## 3. UDP: Gönder ve Devam Et

UDP bağlantı kurmaz, onay beklemez, kaybolanı tekrar göndermez ve sıralama yapmaz. Yaptığı iş azdır: porta bakıp veriyi doğru uygulamaya teslim eder, bozulmayı da checksum ile denetler. Gönderdiği parçaya **datagram** denir.

```text
İstemci  →  DNS sorgusu: "example.com'un IP'si ne?"  →  Sunucu
İstemci  ←  DNS cevabı                               ←  Sunucu

El sıkışma yok, kapanış yok: bir soru, bir cevap.
```

**Neden garantisiz bir protokol isteyelim?** Çünkü bazen geç gelen veri işe yaramaz. Görüntülü görüşmede yarım saniye önceki sesi yeniden istemek, konuşmayı durdurmaktan başka bir şey yapmaz. Küçük bir cızırtı, donmaktan iyidir.

> ⚠️ **"UDP her zaman daha hızlıdır" doğru değildir.** UDP hattın hızını artırmaz; yalnızca el sıkışma ve onay beklemesini ortadan kaldırır. Kazanç **gecikmededir**.

> 💡 UDP kullanan bir uygulama güvenilirliği kendisi ekleyebilir. HTTP/3'ün altındaki **QUIC** böyledir: UDP üzerinde çalışır ama kayıpları fark edip yeniden gönderir.

---

## 4. Başlıkları Karşılaştıralım

**TCP başlığı: 20–60 byte**

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
├───────────────────────────────┬───────────────────────────────┤
│          Source Port          │       Destination Port        │
├───────────────────────────────┴───────────────────────────────┤
│                        Sequence Number                        │
├───────────────────────────────────────────────────────────────┤
│                     Acknowledgment Number                     │
├───────┬───────┬───────────────┬───────────────────────────────┤
│Offset │Rezerve│     Flags     │            Window             │
├───────┴───────┴───────────────┼───────────────────────────────┤
│           Checksum            │        Urgent Pointer         │
├───────────────────────────────┴───────────────────────────────┤
│                        Options (varsa)                        │
└───────────────────────────────────────────────────────────────┘
```

**UDP başlığı: yalnızca 8 byte**

```text
├───────────────────────────────┬───────────────────────────────┤
│          Source Port          │       Destination Port        │
├───────────────────────────────┼───────────────────────────────┤
│            Length             │           Checksum            │
└───────────────────────────────┴───────────────────────────────┘
```

İki çizim arasındaki fark, iki protokolün farkıdır: sıra numarası, onay, bayrak ve pencere alanları UDP'de yoktur.

---

## 5. Hangisi Nerede Kullanılır?

| | TCP | UDP |
|:---|:---|:---|
| **Bağlantı** | Önce el sıkışır | Doğrudan gönderir |
| **Kayıp veri** | Yeniden gönderir | İlgilenmez |
| **Sıralama** | Var | Yok |
| **Hız ayarı** | Var | Yok (gerekirse uygulama yapar) |
| **Başlık** | 20–60 byte | 8 byte |
| **Parçanın adı** | Segment | Datagram |
| **Broadcast / Multicast** | Desteklemez | Destekler |
| **Örnekler** | Web (HTTP/1.1, HTTP/2), e-posta, SSH, FTP | DNS, DHCP, sesli görüşme, oyun, HTTP/3 |

**Kısa kural:**

- Eksik gelirse bozulacak veri (dosya, e-posta, para transferi) → **TCP**
- Geç gelirse işe yaramayacak veri (ses, canlı görüntü, oyun) → **UDP**
- Tek soru, tek cevap (DNS) → çoğunlukla **UDP**

> 💡 DNS normalde UDP kullanır; cevap UDP'ye sığmazsa TCP'ye geçer. Film ve dizi izlerken de çoğunlukla TCP veya QUIC çalışır, çünkü video önceden tampona alınır ve kaybı düzeltecek zaman vardır.

---

## 6. Kendi Bilgisayarınızda Görün

| Sistem | Komut | Ne gösterir? |
|:---|:---|:---|
| Windows | `netstat -ano` | TCP bağlantıları, UDP portları ve işlem numarası (PID) |
| Linux | `ss -tuln` | Dinlenen TCP ve UDP portları |
| Windows (PowerShell) | `Test-NetConnection example.com -Port 443` | O TCP portuna bağlanılabiliyor mu? |

`netstat` çıktısında en sık göreceğiniz durumlar:

| Durum | Anlamı |
|:---|:---|
| **LISTENING** | Uygulama bu portta bağlantı bekliyor |
| **ESTABLISHED** | Bağlantı kurulmuş |
| **TIME_WAIT** | Bağlantı kapandı; geç kalan paketler karışmasın diye kısa süre bekletiliyor (normaldir) |

> 💡 UDP satırlarında durum yazmaz. Çünkü UDP'de bağlantı yoktur.

---

## 📌 Kısa Özet

```text
Port  → Doğru uygulamayı bulur (0–65535)
TCP   → Bağlan (SYN, SYN-ACK, ACK) → numarala → onayla → eksikse tekrarla → kapat (FIN)
UDP   → Gönder ve devam et: onay yok, sıra yok, bekleme yok
Seçim → Eksiksiz olmalıysa TCP, geç kalınca işe yaramıyorsa UDP
```
