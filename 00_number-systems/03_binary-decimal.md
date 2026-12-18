# 🔢 Binary ↔ Decimal Dönüşüm

IP adresindeki her oktet ayrı ayrı çevrilir. Her oktette bit değerleri yeniden baştan başlar: `128 64 32 16 8 4 2 1`.

---

## Binary → Decimal

> 💡 Bit `1` ise o basamağın değeri **toplanır**, `0` ise **yok sayılır**.

### 🔔 Sadece 1 olan bitlerin üslerini al topla: 
IP Adresi: 192.168.1.10 için;
```text
Binary  : 11000000 . 10101000 . 00000001 . 00001010
Gösterim: 2⁷+2⁶      2⁷+2⁵+2³   2⁰         2³+2¹
al topla: 128+64   | 128+32+8 | 1        | 8+2 |
Decimal : 192      . 168      . 1        . 10
```
IP Adresi: 10.5.39.163 için;
```text
Binary  : 00001010 . 00000101 . 00100111 . 10100011
Gösterim: 2³+2¹      2²+2⁰      2⁵+2²+2¹+2⁰   2⁷+2⁵+2¹+2⁰
al topla: 8+2      | 4+1      | 32+4+2+1 | 128+32+2+1 |
Decimal : 10       . 5        . 39       . 163
```
> 💡 **Önemli:** Bit sayımı sağdan **0** ile başlanarak yapılmalıdır.

---

## Decimal → Binary

### 📦 “Kutuda varsa 1, yoksa 0”
> 💡 Decimal sayıyı başlangıçta 'Kutu' kabul et ve her bit değerine soru sor,"Kutu içinde bu değer var mı?" varsa 1 yaz ve çıkar, yoksa 0 yaz ve bir sonraki değere devam et."

IP Adresi: 10.5.39.163 için;

| Oktet | Decimal/Kutu | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 | Binary | Kontrol |
|-------|---------|-----|----|----|----|---|---|---|---|--------|---------|
| 1. | `10` | 0 | 0 | 0 | 0 | **1** | 0 | **1** | 0 | `00001010` | 8+2=10 ✅ |
| 2. | `5` | 0 | 0 | 0 | 0 | 0 | **1** | 0 | **1** | `00000101` | 4+1=5 ✅ |
| 3. | `39` | 0 | 0 | **1** | 0 | 0 | **1** | **1** | **1** | `00100111` | 32+4+2+1=39 ✅ |
| 4. | `163` | **1** | 0 | **1** | 0 | 0 | 0 | **1** | **1** | `10100011` | 128+32+2+1=163 ✅ |

**Sonuç:** `00001010.00000101.00100111.10100011`

```text
Decimal  : 10       . 5        . 39       . 163
Binary   : 00001010 . 00000101 . 00100111 . 10100011
```
