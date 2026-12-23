# 🔀 Switch (Anahtar) Nasıl Çalışır?

Switch, **Layer 2 (Veri Bağlantı Katmanı)** cihazıdır. Ağdaki cihazları birbirine bağlar ve gelen frame'i **yalnızca doğru porta** iletir — hub gibi herkese değil.

> 💡 **Benzetme:** Hub bir megafondur; konuştuğunu herkes duyar. Switch ise akıllı bir postacıdır; mektubu yalnızca doğru adrese götürür.

---

## 1. MAC Adres Tablosu (CAM Tablosu)

Switch'in tüm zekası **MAC Address Table** (CAM — Content Addressable Memory) adı verilen bir tabloya dayanır. Bu tablo, hangi MAC adresinin hangi portta olduğunu tutar.

```
Port | MAC Adresi         | VLAN
-----|--------------------|-----
Fa0/1| AA:BB:CC:DD:EE:01  |  1
Fa0/2| AA:BB:CC:DD:EE:02  |  1
Fa0/3| AA:BB:CC:DD:EE:03  |  1
```

---

## 2. Switch Nasıl Öğrenir? — Dinamik Öğrenme

Switch, MAC adreslerini **kendiliğinden öğrenir**; elle girilmez.

```
Adım 1 — ÖĞRENME (Learning):
  PC-A (AA:...:01), Fa0/1 portundan bir frame gönderir.
  Switch: "Bu porttan AA:...:01 geliyor" → tabloya yazar.

Adım 2 — İLETME (Forwarding):
  Frame'in hedefi AA:...:02 → tabloda Fa0/2'de kayıtlı → oraya gönderir.

Adım 3 — YAYIN (Flooding):
  Hedef MAC tabloda yoksa → geldiği port hariç, aynı VLAN'daki
  tüm portlara gönderilir (flooding).
  Doğru cihaz cevap verince → MAC öğrenilir, tablo güncellenir.
```

> ⚠️ **Aging (Eskime):** Tablodaki kayıtlar varsayılan olarak **300 saniye** sonra silinir. Cihaz sessiz kalırsa öğrenme tekrar başlar.

---

## 3. Frame İletimi ve Hata Kontrolü (Store-and-Forward)

Modern switch'ler standart olarak **Store-and-Forward** yöntemini kullanır:

1. Gelen frame'in **tamamı** belleğe alınır.
2. Frame sonundaki hata kontrol kodu (**FCS — Frame Check Sequence**) incelenerek paketin bozulup bozulmadığı kontrol edilir.
3. Hatalı veya hasarlı frame'ler doğrudan çöpe atılır; yalnızca sağlam veriler hedef porta iletilir.

> 💡 Bu sayede bozuk frame'ler ağda dolaşmaz. Switch atılan frame'i yeniden istemez; eksik veriyi TCP gibi üst katman protokolleri tamamlar.

---

## 4. Collision Domain ve Broadcast Domain

Switch kullanımının ağa kattığı en büyük değer budur:

| | Hub | Switch |
|:---|:---:|:---:|
| **Collision Domain** | Tüm portlar tek domain | Her port ayrı domain ✅ |
| **Broadcast Domain** | Tek domain | Tek domain (VLAN olmadan) |

- Switch, her portu ayrı bir **Collision Domain** yapar → çarpışma olmaz.
- Broadcast Domain'i bölmek için **VLAN** veya **Router** gerekir.

---

## 5. Unicast, Multicast, Broadcast — Switch'in Davranışı

| Frame Türü | Switch Ne Yapar? |
|:---|:---|
| **Unicast (bilinen)** | Yalnızca ilgili porta iletir |
| **Unicast (bilinmeyen)** | Geldiği port hariç, aynı VLAN'daki tüm portlara flood eder |
| **Broadcast** | Geldiği port hariç, aynı VLAN'daki tüm portlara iletir (FF:FF:FF:FF:FF:FF) |
| **Multicast** | Yapılandırmaya göre flood veya filtreler |

---

## Özet

```
Cihaz      Çalıştığı Katman     Zeka       Collision Domain   Broadcast Domain
──────────────────────────────────────────────────────────────────────────────
Hub        Layer 1 (Fiziksel)   Yok        Tek                Tek
Switch     Layer 2 (Data Link)  MAC Tablo  Her port ayrı      Tek (VLAN'sız)
Router     Layer 3 (Ağ)         IP Tablo   Her port ayrı      Her port ayrı
```
