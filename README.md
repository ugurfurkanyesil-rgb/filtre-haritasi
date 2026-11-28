# Filtre Haritası

**IBM x Kodluyoruz · Yeşil Teknoloji ve Sürdürülebilirlik Hackathonu · Konu 8: Deniz ve Okyanusların Korunması**

2021'de Marmara'yı kaplayan müsilaj, gemilerin motor soğutma filtrelerini tıkadı. Filtre Haritası bu sorunu ölçüme çeviriyor: vapurların soğutma suyu filtresine takılan ucuz bir basınç farkı sensörü, Marmara'da dolaşan her gemiyi bir müsilaj ölçüm noktasına dönüştürüyor. Gemilerin konumuyla birleşen ölçümler saat saat güncellenen bir harita oluşturuyor.

> Bu repo bir **hackathon proje fikri ve tarayıcı simülasyonudur**. Harita temsilidir, sayılar senaryodan gelir; gerçek gemi ölçümü değildir.

## Demo

`site/index.html` tarayıcıda doğrudan açılır. GitHub Pages açıksa `.github/workflows/pages.yml` `site/` klasörünü yayınlar (Settings → Pages → Source: GitHub Actions).

Senaryo: 12 vapur, 6 hat, 10 gün. İki bölgede müsilaj gelişir; bir vapurda poşet benzeri ani bir tıkanma yanıltıcı olay olarak eklenmiştir.

| Olay | Senaryo sonucu |
|---|---|
| Adalar çevresi | 4 farklı vapur aynı bölgede hızlı tıkanma → Gün 4'te uyarı, yüzeyde görünmesinden ~3,5 gün önce |
| Mudanya–Gemlik açıkları | 2 vapur → Gün 6'da uyarı, yüzeyde görünmesinden ~2,5 gün önce |
| Tek vapurda ani sıçrama | Komşu gemiler normal → "tekil tıkanma", müsilaj alarmı verilmedi |

Önden uyarı süreleri senaryo varsayımıdır: müsilajın gemilerin su aldığı derinlikte yüzeyden önce yoğunlaştığı kabul edildi. Gerçek fark pilotla ölçülmelidir.

## Nasıl çalışır

1. **Sensör:** Filtrenin giriş ve çıkışı arasındaki basınç farkı (ΔP), bir mikrodenetleyici ve GSM/LoRa bağlantısı. Konum gemi AIS verisinden.
2. **Sinyal:** Filtre ne kadar hızlı tıkanıyorsa (dΔP/dt) geminin geçtiği su o kadar yüklü. Her geminin normal tıkanma hızı öğrenilir, sapma ölçülür.
3. **Ayrım:** Aynı bölgede birden çok gemi birlikte tepki veriyorsa müsilaj uyarısı; tek gemide ani sıçrama tekil tıkanma (poşet, çöp) sayılır.
4. **Çıktı:** Gemiciye "filtreyi temizle" hatırlatması, belediyeye bölge haritası.

## Gerçekçilik

| Parça | Durum |
|---|---|
| Müsilaj filtreyi tıkıyor, ΔP artıyor | Belgelenmiş (akademik vaka çalışması, gemi mühendisleri) |
| Gemiye sensör + veri gönderici | Teknik olarak basit; asıl iş armatör ve klas onayı |
| Aynı rotalarda tekrarlı ölçüm | Şehir Hatları 32 hatta 30 vapur |
| Kurumsal uygunluk | Şehir Hatları İBB iştiraki, İSKİ İBB'ye bağlı |
| Müsilajı yosun/çöp/denizanasından ayırmak | **Açık soru**, pilotla doğrulanacak |
| 20–30 m'deki yoğun katmanı görmek | Sınırlı; gemiler suyu birkaç metre derinlikten alır |

## İlgili proje

**Marmara Sentinel** (`marmara-sentinel` reposu): kıyı pompa istasyonlarında taşmayı ölçen ve azaltan kara tarafı. İki ölçümün eşleştirilmesi uzun vadeli hedeftir.

## Kaynaklar

- [Usluer vd., Effect of mucilage pollution on ship cooling system: A case study (DergiPark)](https://dergipark.org.tr/en/download/article-file/2389795)
- [Türkiye Gazetesi: gemi mühendisleri müsilajın filtrelere etkisini anlatıyor](https://www.turkiyegazetesi.com.tr/yasam/794028.aspx)
- [NTV: Müsilaj 20–30 m derinlikte yoğunlaşıyor](https://www.ntv.com.tr/turkiye/galeri-marmarada-endiselendiren-goruntu-2021-yilina-benzer-bir-kriz-yasanabilir,bjhPOQo_HUGmmQTUQFdr3Q)
- [Wikipedia: Ferries in Istanbul](https://en.wikipedia.org/wiki/Ferries_in_Istanbul)
- [Habertürk: İBB iştiraki Şehir Hatları](https://www.haberturk.com/istanbul-da-deniz-dolmuslar-suya-indirildi-3701546)
- [Sayıştay: İSKİ 2023 Düzenlilik Denetim Raporu](https://sayistay.gov.tr/reports/download/l1QZnqxQep-istanbul-su-ve-kanalizasyon-idaresi-genel-mudurlugu-iski)
