# 🔤 ASCII — Karakter Kodlama Sistemi

## ASCII Nedir? (American Standard Code for Information Interchange)
ASCII (okunuşu: aski), bilgisayarlarda harfleri, sayıları ve sembolleri temsil etmek için kullanılan bir kodlama sistemidir.

### 💡 Neden İhtiyaç Duyuldu?
Bilgisayarlar yalnızca 0 ve 1 anlar. Ama insanlar harf ve sembollerle iletişim kurar. ASCII, bu iki dünya arasında bir köprü görevi görür.

**Örnek: Küçük Harfler:**

| Harf | Binary(ikilik) | Decimal(onluk) | Hex(onaltılık) |
|------|--------|---------|-----|
| a | 01100001 | 097 | 61 |
| b | 01100010 | 098 | 62 |
| c | 01100011 | 099 | 63 |
| d | 01100100 | 100 | 64 |
| e | 01100101 | 101 | 65 |
| f | 01100110 | 102 | 66 |
| g | 01100111 | 103 | 67 |
| h | 01101000 | 104 | 68 |
| i | 01101001 | 105 | 69 |
| j | 01101010 | 106 | 6A |
| k | 01101011 | 107 | 6B |
| l | 01101100 | 108 | 6C |
| m | 01101101 | 109 | 6D |
| n | 01101110 | 110 | 6E |
| o | 01101111 | 111 | 6F |
| p | 01110000 | 112 | 70 |
| q | 01110001 | 113 | 71 |
| r | 01110010 | 114 | 72 |
| s | 01110011 | 115 | 73 |
| t | 01110100 | 116 | 74 |
| u | 01110101 | 117 | 75 |
| v | 01110110 | 118 | 76 |
| w | 01110111 | 119 | 77 |
| x | 01111000 | 120 | 78 |
| y | 01111001 | 121 | 79 |
| z | 01111010 | 122 | 7A |

**Örnek: "TCP" (ağ terimi) ASCII kodlaması:**

| Sistem | Karşılık |
|--------|---------|
| Binary | `01010100 01000011 01010000` |
| Decimal | `084 067 080` |
| Hex | `54 43 50` |

> 💡 **Ağ ile bağlantısı:** Telnet protokolü veriyi doğrudan ASCII karakterleri olarak taşır. SMTP, HTTP başlıkları ve FTP komutları da ASCII tabanlıdır. Bu nedenle ASCII, ağ iletişiminin temel yapı taşlarından biridir.

**ASCII Özeti — Toplam 128 Karakter:**

| Grup | Aralık | Örnekler |
|------|--------|---------|
| Kontrol karakterleri | 0–31 | TAB, ENTER, ESC, BACKSPACE |
| Semboller & noktalama | 32–47 | (boşluk) ! " # $ % & ' ( ) * + , - . / |
| Rakamlar | 48–57 | 0 1 2 3 4 5 6 7 8 9 |
| Semboller | 58–64 | : ; < = > ? @ |
| Büyük harfler | 65–90 | A → Z |
| Semboller | 91–96 | [ \ ] ^ _ ` |
| Küçük harfler | 97–122 | a → z |
| Semboller | 123–126 | { \| } ~ |
| Kontrol karakteri | 127 | DEL |

> ⚠️ **Not:** ASCII yalnızca 0–127 arasındaki temel karakterleri kapsar (İngilizce harfler, rakamlar ve bazı semboller).
Türkçe ğ, ş, ı, ö, ü, ç gibi karakterler ASCII’de bulunmaz.
Bu karakterler için Extended ASCII (ISO-8859-9) gibi eski genişletilmiş kodlamalar veya günümüzde standart olan Unicode (UTF-8) kullanılır.

- [tr.wikipedia.org/wiki/ASCII](https://tr.wikipedia.org/wiki/ASCII)
- [en.wikipedia.org/wiki/ASCII](https://en.wikipedia.org/wiki/ASCII)
- [ascii-code.com](https://www.ascii-code.com)
- [unicode.org](https://unicode.org)
