# Yazım Kuralları

Bu kitaba sayfa eklerken veya sayfa düzeltirken bu kurallara uyulur.

## 1. Kapsam

1. Okur, ağ konusuna yeni başlayan biridir. Bilmediği varsayılan her terim ilk geçtiği yerde bir cümleyle açıklanır.
2. Kitap **temel ağ bilgisini** anlatır. Bir konu bunu anlamaya yardım etmiyorsa kitaba girmez.
3. Komutlarda sıra Windows, Linux, gerekiyorsa Cisco'dur. Başka ürün ve marka anlatılmaz.

## 2. Tekrar ve şişirme

1. Her konunun **tek bir ana sayfası** vardır ve ayrıntı yalnızca orada anlatılır. Başka sayfada gerekiyorsa bir iki cümle yeter.
2. Yeni bölüm açmadan önce konu kitapta aranır. Varsa oradaki metin geliştirilir.
3. Aynı yöntem için en fazla iki örnek verilir: biri kolay, biri farklı bir durumu gösteren.
4. Özet yalnızca uzun sayfalara konur ve yeni bilgi içermez.
5. Bir bölüm silinmeden önce içindeki bilginin başka yerde durduğu kontrol edilir. Yoksa önce taşınır.

## 3. Doğruluk

1. Emin olunmayan bilgi yazılmaz; önce RFC, IANA veya üreticinin belgesinden doğrulanır.
2. "Her zaman", "asla", "mutlaka" yalnızca istisnası yoksa kullanılır. İstisna varsa yazılır.
3. Sayfalar birbiriyle çelişmez. Bir bilgi değişince sözlük dahil geçtiği her yerde düzeltilir.
4. Subnet hesapları `tools/` içindeki araçlarla kontrol edilir.
5. Benzetme konuyu kolaylaştırır ama yanlış bilgi öğretmez.
6. Zamanla değişen bilgiye (hız, sürüm, istatistik) yıl yazılır.

## 4. Örnek değerler

| Ne | Kullanılacak değer |
|---|---|
| Yerel ağ | `192.168.1.0/24`, gateway `192.168.1.1` |
| Büyük şirket ağı | `10.0.0.0/8` içinden |
| Public IP | `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` |
| IPv6 | `2001:db8::/32` içinden |
| MAC | `AA:AA:AA:AA:AA:01`, `AA:AA:AA:AA:AA:02` |
| Şirket | Adatum, Contoso, Fabrikam |
| Domain | `example.com`, iç ağda `sirket.internal` |

1. Gerçek şirketlere ait IP blokları örnek olarak yazılmaz.
2. `google.com`, `8.8.8.8` ve `1.1.1.1` gibi herkesin deneyebileceği adresler komutlarda kullanılabilir. Çıktının okurda farklı olabileceği belirtilir.

## 5. Dil

1. Okura "sen" veya "siz" denebilir, ama aynı cümlede ikisi karıştırılmaz.
2. Cümleler kısa ve sadedir. Bir cümle tek bir şey anlatır.
3. Yerleşik terimler İngilizce kalır: router, switch, gateway, subnet, broadcast, frame, port, firewall. Türkçe karşılığı ilk geçişte parantez içinde verilebilir.
4. İngilizce terime ve kısaltmaya gelen ek kesme işaretiyle ayrılır: router'da, IP'si, VLAN'lar.
5. Cümle içinde gereksiz büyük harf kullanılmaz.

## 6. Sayfa düzeni

1. Sayfa tek bir `#` başlıkla başlar. Ardından konunun ne işe yaradığını anlatan bir iki cümle gelir.
2. Sıra şöyledir: ne olduğu, neden gerektiği, nasıl çalıştığı, örnek.
3. Başlık seviyesi atlanmaz: `##` altında `###` kullanılır.
4. Karşılaştırma için tablo, sıralı işlem için numaralı liste, akış için çizim kullanılır.
5. Komut, çıktı ve çizimler kod bloğuna yazılır. Kod bloğunun dili belirtilir (`text`, `bash`, `powershell`).
6. 💡 ipucu, ⚠️ uyarı içindir. Başlıkta en fazla bir emoji bulunur, düz metinde emoji kullanılmaz.
7. Örnek alınacak sayfa: `02_models/02_tcp-and-udp.md`.

## 7. Dosyalar ve bağlantılar

1. Dosya adı küçük harfli, İngilizce ve tirelidir: `00_mac-and-arp.md`. Baştaki numara okuma sırasıdır.
2. Bir sayfa, kendinden sonra anlatılan bir konuyu biliniyor saymaz.
3. Sayfalar birbirine bağlantı vermez, "şu sayfaya bakın" denmez. Dosya adı değişince bağlantılar bozulur.
4. Dış bağlantı yalnızca resmi veya kalıcı kaynaklara verilir.

## 8. Dokunulmayacak dizinler

`ports/`, `tools/` ve `images/` dizinlerinde hiçbir dosya değiştirilmez, silinmez, taşınmaz; yeni dosya da eklenmez. Hata bulunursa yazara haber verilir. Bu kural diğer bütün kurallardan önce gelir.

## 9. Bitirmeden önce

- [ ] `ports/`, `tools/` ve `images/` dizinlerine dokunulmadı.
- [ ] Bilgiler ve hesaplar doğrulandı.
- [ ] Konu başka sayfada tekrar etmiyor, başka sayfayla çelişmiyor.
- [ ] Örnek değerler 4. bölüme uygun.
- [ ] Aynı cümlede "sen" ve "siz" karışmıyor.
- [ ] Tablolar ve çizimler önizlemede düzgün görünüyor.
- [ ] Yeni terim sözlüğe eklendi.
