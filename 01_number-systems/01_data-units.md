# 🗃️ Veri Birimleri

## Bit ve Byte

| Birim | Slogan | Kök | Değer | Kullanım |
|---|---|---|---|---|
| Bit | En küçük veri | Binary Digit | `0` veya `1` | Ağ hızları (Mbps, Gbps) |
| Byte | 8 bitlik anlam | — | `00000000`–`11111111` (0–255) | Dosya boyutları (KB, MB, GB) |

> 💡 Küçük **b** = bit (hız), Büyük **B** = Byte (boyut). 100 M**b**ps hızla saniyede 100/8 = **12,5 MB** dosya indirilir.

---

## Oktet (Octet)

🔍 "Octet", Latince *octo* (sekiz) kelimesinden türemiştir ve tam olarak 8 bitten oluşan veri grubunu ifade eder. Bir sayı sistemi değildir. IPv4 adresleri 4 oktetten oluşur.

| Birim | Slogan | Kök | Örnek | Kullanım |
|---|---|---|---|---|
| Oktet | 8 parçalı | Latince "octo" (8) | her oktet min 0, max 255 değerini alabilir | IPv4 adresleri 4 oktetten oluşur |

> 📝 **Not:** Octet ve Octal aynı kökten gelir. Her ikisi de Latince *octo* (sekiz) kelimesinden türemiştir. Ancak Octet 8 bitlik veri grubunu, Octal ise 8 tabanlı sayı sistemini ifade eder. Octal ağ adreslerinde kullanılmaz; daha çok Linux dosya izinlerinde karşınıza çıkar (örn. `chmod 755`).

## Hextet

🔍 "Hextet" bir sayı sistemi değildir. 16 bitten oluşan bir veri birimi/gruplama kavramıdır. Hexadecimal ile ilişkilidir ama aynı şey değildir.

| Birim | Slogan | Kök | Örnek | Kullanım |
|--------|--------|-----|-------|-------|
| Hextet | 16 bitlik grup | "Hexadecimal" (16'lık) + "octet" kelimelerinden türetilmiştir | Her hextet 0x0000–0xFFFF (0–65535) arası değer alır | IPv6 adresleri 8 hextet'ten oluşur |

## Nibble

🔍 "Nibble" bir sayı sistemi değildir. 4 bitten oluşan, yarım byte'lık veri grubudur. Binary'den Hexadecimal'e dönüşümün temel yapı taşıdır.

| Birim | Slogan | Kök | Örnek | Kullanım |
|--------|--------|-----|-------|-------|
| Nibble | 4 bitlik yarım bayt | İngilizce "nibble" (ısırmak) | `1010` = `A` (hex) | Her hex karakteri tam olarak 1 nibble'a karşılık gelir |

> 💡 **İpucu:** 1 Oktet = 2 Nibble = 8 bit. Bu yüzden binary→hex dönüşümünde dörder dörder gruplandırılır.

---

## Word

🔍 "Word", 16 bitten (2 Oktet) oluşan bir veri birimidir.

| Birim | Slogan | Kök | Örnek | Kullanım |
|--------|--------|-----|-------|-------|
| Word | 16 bitlik veri | Bilgisayar mimarisi | `0`–`65535` arası değer alır | Port numaraları (TCP/UDP) 16 bittir |

> 📝 **Not:** Word'ün boyutu bağlama göre değişir. Buradaki 16 bit, x86/Windows geleneğidir. Ağ standartlarında (RFC) ise "word" 32 bittir; IPv4 başlığındaki IHL alanı da 32 bitlik word sayar.

## Dword

🔍 "Dword" (Double Word), 32 bitten (4 Oktet) oluşan veri birimidir.

| Birim | Slogan | Kök | Örnek | Kullanım |
|--------|--------|-----|-------|-------|
| Dword | 32 bitlik çift kelime | Double + Word | `192.168.1.1` (toplam 32 bit) | IPv4 adresinin tamamı ve IPv4 başlık satırları |

---
