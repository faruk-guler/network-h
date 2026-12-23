# 🆔 MAC Adresi ve ARP Protokolü

## MAC Adresi (Media Access Control) Nedir?

Her ağ kartının (NIC) fabrikada atanan **fiziksel adresidir**. Dünyada tek olması amaçlanır, ama yazılımla değiştirilebilir. Güncel telefon ve bilgisayarlar ise gizlilik için Wi-Fi ağlarında bunun yerine **rastgele bir MAC** kullanabilir.

- **Uzunluk:** 48 bit (6 byte)
- **Format:** `AA:BB:CC:DD:EE:FF` veya `AA-BB-CC-DD-EE-FF`
- **Hexadecimal:** 0-9 ve A-F karakterleri kullanılır

### Yapısı

```text
AA:BB:CC:DD:EE:FF
└──────┘ └──────┘
 OUI       NIC
(Üretici)  (Benzersiz)
```

| Bölüm | Bit | Açıklama |
| :--- | :--- | :--- |
| **OUI** (İlk 3 byte) | 24 bit | Üretici kodu (IEEE tarafından atanır) |
| **NIC** (Son 3 byte) | 24 bit | Cihaza özel benzersiz numara |

### Bilinen OUI Örnekleri

| OUI | Üretici |
| :--- | :--- |
| `00:1A:2B` | Ayecom Technology |
| `00:50:56` | VMware |
| `DC:A6:32` | Raspberry Pi |
| `F4:5C:89` | Apple |
| `00:0C:29` | VMware Virtual NIC |

### Özel MAC Adresleri

| Adres | Anlamı |
| :--- | :--- |
| `FF:FF:FF:FF:FF:FF` | **Broadcast** (tüm cihazlara) |
| `01:00:5E:xx:xx:xx` | **Multicast** (gruba) |

### MAC Adresini Görme

| Sistem | Komut | Nereye bakılır? |
| :--- | :--- | :--- |
| Windows | `ipconfig /all` | "Physical Address" (Fiziksel Adres) satırı |
| Windows | `getmac` | Yalnızca MAC adresleri listelenir |
| Linux | `ip link show` | "link/ether" satırı |
| Linux | `ifconfig` | "ether" satırı |
| Mac | `ifconfig en0` | "ether" satırı |

## 🔗 ARP (Address Resolution Protocol) Nedir?

RFC 826 ile tanımlanan, IP adresinden MAC adresini bulan protokoldür. Öğrenilen IP-MAC eşleşmeleri RAM'de geçici olarak saklanır. Bilgisayar kapatılınca veya süre dolunca silinir. Bu sayede aynı cihaza her veri gönderildiğinde tekrar ARP isteği yapılmaz.

> **"IP adresini biliyorum, ama kapıyı çalmak için isim lazım."**

---

### ARP Nasıl Çalışır?

```text
PC-A (192.168.1.10): "192.168.1.20'nin MAC adresi ne?"

1. ARP Request (Broadcast):
   "Kim 192.168.1.20? MAC'ini bana söyle!"
   → FF:FF:FF:FF:FF:FF (Herkese gönderilir)

2. ARP Reply (Unicast):
   PC-B: "Ben 192.168.1.20'yim, MAC'im AA:AA:AA:AA:AA:02"
   → Sadece PC-A'ya gönderilir

3. PC-A, ARP tablosuna yazar:
   192.168.1.20 → AA:AA:AA:AA:AA:02
```

### Hedef Başka Ağdaysa: Gateway'in MAC'i Sorulur

ARP isteği broadcast'tir ve router'dan geçmez. Bu yüzden cihaz, başka ağdaki bir hedefin MAC adresini öğrenemez; onun yerine **gateway'in** MAC adresini sorar.

```text
PC-A (192.168.1.10/24) → Web sunucusu (203.0.113.10)

1. PC-A: "203.0.113.10 benim ağımda mı?" → Hayır, paket gateway'e gidecek.

2. ARP Request (Broadcast):
   "Kim 192.168.1.1? MAC'ini bana söyle!"   ← Sunucuyu değil, gateway'i sorar

3. ARP Reply (Unicast):
   Gateway: "Ben 192.168.1.1'im, MAC'im 00:1A:2B:3C:4D:5E"

4. PC-A paketi gönderir:
   Hedef IP  : 203.0.113.10        → Web sunucusu
   Hedef MAC : 00:1A:2B:3C:4D:5E   → Gateway
```

> 💡 **Kısa kural:** Hedef aynı ağdaysa hedefin, başka ağdaysa gateway'in MAC adresi sorulur. Hedef IP ise iki durumda da asıl hedefin adresidir.

### ARP Tablosunu Görme

`arp -a` komutu Windows ve Mac'te hazır gelir. Linux'ta `ip neigh` kullanılır; `arp` yeni sürümlerde kurulu olmayabilir. Örnek çıktı (Windows):

```text
192.168.1.1    00-1a-2b-3c-4d-5e    dynamic
192.168.1.20   aa-aa-aa-aa-aa-02    dynamic
```

### ARP Tablosunu Temizleme

Yönetici yetkisi gerekir ve komut sisteme göre değişir:

| Sistem | Komut |
| :--- | :--- |
| Windows | `arp -d *` |
| Linux | `sudo ip neigh flush all` |
| Mac | `sudo arp -d -a` |
