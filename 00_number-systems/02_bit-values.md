# ✖️ İkinin Kuvvetleri

Binary sistemde her basamak, sağındakinin iki katıdır. IP adresi, subnet mask ve host hesaplarının tamamı bu sayılara dayanır.

## Bir Oktetin Bit Değerleri

| Bit Pozisyonu | 8. Bit | 7. Bit | 6. Bit | 5. Bit | 4. Bit | 3. Bit | 2. Bit | 1. Bit |
|:--------------|:-------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|
| Gösterim (2ⁿ) |   2⁷    |   2⁶   |   2⁵   |   2⁴   |   2³   |   2²   |   2¹   |   2⁰   |
| Decimal Değer | **128** | **64** | **32** | **16** | **8**  | **4**  | **2**  | **1**  |

**Örnek:** 2⁷ = 2 × 2 × 2 × 2 × 2 × 2 × 2 = 128

> 💡 Sağdan sola her adımda değer **iki katına** çıkar. Sekiz değerin toplamı 255'tir; bir oktetin alabileceği en büyük sayı da budur.

> 💡 Üslü sayıların kuralı gereği sıfır hariç herhangi bir sayının 0. kuvveti 1 olur.

---

## Daha Büyük Kuvvetler

Subnet hesaplarında toplam IP sayısını bulmak için kullanılır:

| Kuvvet | Değer |
|:---:|---:|
| 2⁸ | 256 |
| 2⁹ | 512 |
| 2¹⁰ | 1.024 |
| 2¹¹ | 2.048 |
| 2¹² | 4.096 |
| 2¹⁶ | 65.536 |
| 2³² | 4.294.967.296 |

> 💡 2³², IPv4'teki toplam adres sayısıdır (~4,3 milyar).
