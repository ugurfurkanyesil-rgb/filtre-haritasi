<p align="center">
  <a href="https://ugurfurkanyesil-rgb.github.io/filtre-haritasi/"><img src="docs/banner.svg" alt="Filtre Haritası: vapurların soğutma filtrelerinden canlı müsilaj haritası" width="100%"></a>
</p>

<p align="center">
  <a href="https://ugurfurkanyesil-rgb.github.io/filtre-haritasi/"><img alt="Canlı demo" src="https://img.shields.io/badge/canl%C4%B1%20demo-a%C3%A7-22b8c9?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="IBM x Kodluyoruz Hackathon 2026" src="https://img.shields.io/badge/IBM%20x%20Kodluyoruz-Hackathon%202026-0d6c84">
  <img alt="Konu 8: Deniz kirliliği" src="https://img.shields.io/badge/konu%208-deniz%20kirlili%C4%9Fi-22b8c9">
  <img alt="Durum: fikir ve simülasyon" src="https://img.shields.io/badge/durum-fikir%20%2B%20sim%C3%BClasyon-fb8c4c">
  <a href="https://github.com/ugurfurkanyesil-rgb/filtre-haritasi/actions/workflows/pages.yml"><img alt="Pages" src="https://github.com/ugurfurkanyesil-rgb/filtre-haritasi/actions/workflows/pages.yml/badge.svg"></a>
</p>

2021'de Marmara'yı kaplayan müsilaj, gemilerin motor soğutma filtrelerini tıkadı. **Filtre Haritası** bu sorunu ölçüme çeviriyor: vapurların soğutma suyu filtresine takılan ucuz bir basınç farkı sensörü, Marmara'da dolaşan her gemiyi bir müsilaj ölçüm noktasına dönüştürüyor. Gemilerin konumuyla birleşen ölçümler saat saat güncellenen bir harita oluşturuyor.

> **Not:** Bu repo IBM x Kodluyoruz Yeşil Teknoloji ve Sürdürülebilirlik Hackathonu için hazırlanmış bir proje fikri ve tarayıcı simülasyonudur. Harita temsilidir, sayılar senaryodan gelir; gerçek gemi ölçümü değildir.

## İçindekiler

- [Demo](#demo)
- [Problem](#problem)
- [Nasıl çalışır](#nasıl-çalışır)
- [Donanım](#donanım)
- [Senaryo sonuçları](#senaryo-sonuçları)
- [Ne kadar gerçekçi](#ne-kadar-gerçekçi)
- [Proje yapısı](#proje-yapısı)
- [Yol haritası](#yol-haritası)
- [İlgili proje](#ilgili-proje)
- [Kaynaklar](#kaynaklar)

## Demo

**[ugurfurkanyesil-rgb.github.io/filtre-haritasi](https://ugurfurkanyesil-rgb.github.io/filtre-haritasi/)**

<p align="center"><a href="https://ugurfurkanyesil-rgb.github.io/filtre-haritasi/"><img src="docs/demo.png" alt="Demo: canlı Marmara haritası, uyarılar, gemiler ve etki panelleri" width="100%"></a></p>

Az yazılı, tıklayarak gezilen bir panel: üstte hikâyeler (Sorun, Fikir, Nasıl?, Uydu, Etki, Maliyet), solda canlı harita, sağda Uyarılar, Gemiler ve Etki sekmeleri. 12 vapur, 6 hat ve 10 günlük senaryo; uydu katmanı bulutlu geçişleri gösterir. Kurulum gerekmez; `site/index.html` herhangi bir tarayıcıda açılır.

## Problem

- Müsilaj gemilerin soğutma filtrelerini tıkıyor; bir vaka çalışmasına göre filtre %60 tıkandığında ana makine yavaşlatma moduna geçiyor ([Usluer vd.](https://dergipark.org.tr/en/download/article-file/2389795)).
- Uzman ölçümlerine göre müsilaj özellikle 20–30 m derinlikte yoğunlaşıyor ([NTV](https://www.ntv.com.tr/turkiye/galeri-marmarada-endiselendiren-goruntu-2021-yilina-benzer-bir-kriz-yasanabilir,bjhPOQo_HUGmmQTUQFdr3Q)); uydular yalnız yüzeyi görüyor.
- Marmara'yı sürekli ve yaygın izlemek pahalı; ama her gün aynı rotalardan geçen yüzlerce gemi var.

## Nasıl çalışır

1. **Ölç:** Filtrenin giriş ve çıkışı arasındaki basınç farkı (ΔP) sürekli ölçülür; konum AIS verisinden gelir.
2. **Sinyal:** Filtrenin tıkanma hızı (dΔP/dt) geminin geçtiği suyun yükünü gösterir. Her geminin normal tıkanma hızı öğrenilir.
3. **Ayır:** Aynı bölgede birden çok gemi birlikte tepki veriyorsa **müsilaj uyarısı**; tek gemide ani sıçrama **tekil tıkanma** (poşet, çöp) sayılır.
4. **Bildir:** Gemiciye "filtreyi temizle" hatırlatması, belediyeye ve araştırmacılara bölge haritası.

## Donanım

| Bileşen | Görev |
|---|---|
| Fark basınç sensörü | Filtre girişi ile çıkışı arasındaki ΔP |
| Mikrodenetleyici (ör. ESP32) | Örnekleme, filtreleme, olay tespiti |
| GSM / LoRa modülü | Veriyi karaya gönderme |
| Gemi AIS verisi | Konum (mevcut) |

## Senaryo sonuçları

| Olay | Sonuç |
|---|---|
| Adalar çevresi | 4 farklı vapur → Gün 4'te uyarı, yüzeyde görünmesinden ~3,5 gün önce |
| Mudanya–Gemlik açıkları | 2 vapur → Gün 6'da uyarı, yüzeyde görünmesinden ~2,5 gün önce |
| Tek vapurda ani sıçrama | Komşu gemiler normal → müsilaj alarmı verilmedi |

Önden uyarı süreleri senaryo varsayımıdır: müsilajın gemilerin su aldığı derinlikte yüzeyden önce yoğunlaştığı kabul edildi. Gerçek fark pilotla ölçülmelidir.

## Ne kadar gerçekçi

| Parça | Durum |
|---|---|
| Müsilaj filtreyi tıkıyor, ΔP artıyor | ✅ Belgelenmiş (vaka çalışması, gemi mühendisleri) |
| Gemiye sensör + veri gönderici | ✅ Teknik olarak basit; asıl iş armatör ve klas onayı |
| Aynı rotalarda tekrarlı ölçüm | ✅ Şehir Hatları 32 hatta 30 vapur |
| Kurumsal uygunluk | ✅ Şehir Hatları İBB iştiraki, İSKİ İBB'ye bağlı |
| Müsilajı yosun, çöp ve denizanasından ayırmak | ⚠️ Açık soru, pilotla doğrulanacak |
| 20–30 m'deki yoğun katmanı görmek | ⚠️ Sınırlı; gemiler suyu birkaç metre derinlikten alır |

## Proje yapısı

```
filtre-haritasi/
├── site/index.html              # Tek dosyalık interaktif demo (HTML/CSS/JS)
├── docs/
│   ├── banner.svg
│   └── demo.png
└── .github/workflows/pages.yml  # site/ klasörünü GitHub Pages'e yayınlar
```

## Yol haritası

- [x] Senaryo simülasyonu ve demo
- [ ] Filtre ΔP sensörü ile tezgâh prototipi (ESP32 + fark basınç sensörü)
- [ ] Birkaç vapurla pilot ve gerçek ΔP verisi
- [ ] Müsilaj / diğer tıkanma ayrımı için sınıflandırıcı
- [ ] Marmara Sentinel ile kara–deniz eşleştirmesi

## İlgili proje

**[Marmara Sentinel](https://github.com/ugurfurkanyesil-rgb/marmara-sentinel)**: Kıyı pompa istasyonlarında taşmayı ölçen ve azaltan kara tarafı. İki ölçümün eşleştirilmesi uzun vadeli hedeftir.

## Kaynaklar

- [Usluer vd., Effect of mucilage pollution on ship cooling system: A case study (DergiPark)](https://dergipark.org.tr/en/download/article-file/2389795)
- [Türkiye Gazetesi: gemi mühendisleri müsilajın filtrelere etkisini anlatıyor](https://www.turkiyegazetesi.com.tr/yasam/794028.aspx)
- [NTV: Müsilaj 20–30 m derinlikte yoğunlaşıyor](https://www.ntv.com.tr/turkiye/galeri-marmarada-endiselendiren-goruntu-2021-yilina-benzer-bir-kriz-yasanabilir,bjhPOQo_HUGmmQTUQFdr3Q)
- [Wikipedia: Ferries in Istanbul](https://en.wikipedia.org/wiki/Ferries_in_Istanbul)
- [Habertürk: İBB iştiraki Şehir Hatları](https://www.haberturk.com/istanbul-da-deniz-dolmuslar-suya-indirildi-3701546)
- [Sayıştay: İSKİ 2023 Düzenlilik Denetim Raporu](https://sayistay.gov.tr/reports/download/l1QZnqxQep-istanbul-su-ve-kanalizasyon-idaresi-genel-mudurlugu-iski)
