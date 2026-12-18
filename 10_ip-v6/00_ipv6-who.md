# 🚀 Geleceğin İnternet Adresi: IPv6

## Neden IPv6'ya İhtiyaç Var?

IPv4 adresleri 32 bitten oluşur ve toplamda yaklaşık **4,3 milyar** farklı adres üretilebilir. Kulağa çok gibi gelse de günümüzde milyarlarca telefon, bilgisayar ve akıllı cihaz internete bağlanmaktadır. Bu nedenle IPv4 adresleri **2011 yılında fiilen tükendi.**

IPv6 bu sorunu çözmek için geliştirildi. 128 bit uzunluğundaki yapısıyla pratik olarak **sınırsız sayıda** adres üretilebilir.

> 💡 **Gerçek:** IPv6 ile dünyadaki her kum tanesine bir IP adresi versek bile adresler bitmez!

---

## IPv6 Adresi Nasıl Görünür?

IPv4'te adresler **nokta** ile ayrılmış 4 sayı grubundan oluşur:

```
192.168.1.1
```

IPv6'da ise adresler **iki nokta üst üste** ile ayrılmış 8 gruptan oluşur ve her grup **onaltılık (hexadecimal)** sayılarla yazılır:

```
2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

| Özellik | IPv4 | IPv6 |
|---------|------|------|
| Bit uzunluğu | 32 bit | 128 bit |
| Format | Onluk (0-9) | Onaltılık (0-9, A-F) |
| Ayırıcı | Nokta (.) | İki nokta (:) |
| Örnek | 192.168.1.1 | 2001:db8::1 |

---

## IPv6 Adresi Nasıl Kısaltılır?

IPv6 adresleri çok uzun göründüğünden iki kısaltma kuralı kullanılır.

### Kural 1: Başındaki Sıfırları Sil

Her gruptaki **baştaki sıfırlar** silinebilir.

```
Uzun hali:  2001:0db8:0000:0042:0000:8a2e:0370:7334
Kısa hali:  2001:db8:0:42:0:8a2e:370:7334
```

### Kural 2: Ardışık Sıfır Gruplarını "::" ile Göster

Yan yana sıfır grupları **"::"** ile kısaltılabilir. Ancak bu kısaltma **yalnızca bir kez** kullanılabilir.

```
Uzun hali:  2001:0db8:0000:0000:0000:0000:0000:0001
Kısa hali:  2001:db8::1
```

⚠️ **Dikkat:** "::" iki kez kullanılırsa adresin hangi kısmının kaç sıfırdan oluştuğu bilinemez, bu yüzden hatalıdır.

```
❌ Yanlış: 2001::db8::1
✅ Doğru:  2001:db8::1
```

---

## IPv6 Adres Türleri

IPv6'da üç temel adres türü vardır:

### 1. Unicast (Tekil) — Tek Bir Cihaza

Bir cihaza özgü adrestir. En yaygın kullanılan türdür.

- **Global Unicast:** İnternette kullanılan genel adresler. IPv4'teki public IP'ye karşılık gelir. `2000::/3` bloğundadır, yani `2` veya `3` ile başlar (örn. `2001:...`).
- **Link-Local:** Yalnızca aynı ağ segmentinde geçerlidir, dışarı çıkamaz. Her cihazda otomatik oluşur. `fe80::` ile başlar.
- **Unique Local:** Özel ağlarda kullanılır. IPv4'teki `192.168.x.x` adreslerine karşılık gelir. Ayrılan blok `fc00::/7`'dir; pratikte `fd` ile başlar.

### 2. Multicast (Çoğul) — Bir Gruba

Bir paketi aynı anda birden fazla cihaza gönderir. IPv4'teki broadcast'in yerini almıştır.

> ⚠️ **Not:** IPv6'da broadcast **yoktur**, bunun yerine multicast kullanılır.

### 3. Anycast (Herhangi Birine) — En Yakın Cihaza

Aynı adres birden fazla cihaza atanır. Paket bu cihazların **en yakınına** iletilir. Genellikle DNS sunucularında kullanılır.

---

## IPv4'ten IPv6'ya Geçiş

İnternet bir anda IPv6'ya geçemez. Bu nedenle geçiş döneminde her iki protokol bir arada kullanılır. Üç temel geçiş mekanizması vardır:

### 1. Dual-Stack (Çift Yığın)

Bir cihazda hem IPv4 hem de IPv6 adresi aynı anda bulunur. Hedefe göre uygun protokol otomatik seçilir. Günümüzdeki modern cihazların büyük çoğunluğu bu yöntemi kullanır.

```
Bir cihazın iki adresi olabilir:
IPv4: 192.168.1.10
IPv6: 2001:db8:acad:1::10
```

### 2. Tunneling (Tünelleme)

IPv6 paketlerinin, henüz IPv6 desteklemeyen IPv4 altyapısı üzerinden taşınmasını sağlar. IPv6 paketi bir IPv4 paketinin içine kapsüllenir, karşı uçta tekrar açılır. Aşağıdaki üç otomatik yöntem bugün **tarihseldir**; yeni kurulumlarda kullanılmaz.

- **6to4:** Otomatik tünelleme; her IPv4 adresine karşılık bir IPv6 prefix üretir.
- **Teredo:** NAT arkasındaki cihazların IPv6 tüneli kurabilmesini sağlar (UDP üzerinden).
- **ISATAP:** Kurum içi (intranet) IPv4 ağlarında IPv6 tüneli oluşturur.

### 3. NAT64 / DNS64

IPv6-only (yalnızca IPv6 adresi olan) cihazların, IPv4-only sunuculara erişmesini sağlayan çeviri mekanizmasıdır.

- **DNS64:** IPv4 adresini sentezlenmiş bir IPv6 adresine çevirir.
- **NAT64:** IPv6 paketini alır, IPv4 paketine dönüştürür ve hedefe iletir.

> 💡 **Güncel Eğilim:** ISP'ler yeni aboneliklerde giderek daha fazla **IPv6-only + NAT64** modelini benimsemektedir.

---

## Özet

| Konu | Özet |
|------|------|
| Neden çıktı? | IPv4 adresleri tükendi |
| Kaç bit? | 128 bit |
| Format | Onaltılık, iki nokta ile ayrılır |
| Kısaltma | Baştaki sıfırlar silinir, ardışık sıfırlar "::" olur |
| Broadcast | Yoktur, multicast kullanılır |
| Geçiş | Dual-Stack, Tunneling (6to4, Teredo) ve NAT64/DNS64 |

