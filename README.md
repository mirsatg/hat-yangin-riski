# Hat Güzergâhı Yangın Riski · Urla Yarımadası (2026)

Enerji hatlarının geçtiği koridorlarda orman yangını riskini uydu verisi ve makine öğrenmesiyle hat bazında puanlayan interaktif bir harita.

**Canlı site:** https://mirsatg.github.io/hat-yangin-riski/

![Önizleme](preview.png)

## Öne çıkanlar

- **263 km** hat 500 m'lik parçalara bölündü ve her parça 2026 yangın riski yüzeyine göre puanlandı.
- **84 km** çok yüksek riskte; **11 km** hem riskli hem de en yakın yola 1 km'den uzak.
- Model 2026 yangınlarını görmeden kuruldu. 2026'da yanan alanın **%82'si** modelin en yüksek risk sınıfına denk geldi.
- Geriye dönük test: Risk haritası hava durumuyla birleştirildiğinde, 2026 yazında yanan alanın **%91'i** sistemin alarm vereceği günlerde yandı.

## Sitede neler var

- Risk eşiği kaydırıcısı ve hat segmentleri
- Model ve gerçek karşılaştırma perdesi (risk tahmini / uydudan tespit edilen yanık alanlar)
- Öncelikli 20 müdahale noktası, erişim filtresi ve CSV saha listesi
- 2026 sezonunu gün gün oynatan geriye dönük test

## Veri kaynakları

NASA FIRMS (MODIS/VIIRS), EFFIS, ESA WorldCover, SRTM, GHSL, TerraClimate, CHIRPS, MODIS NDVI/NDMI (Google Earth Engine), Open-Meteo (ERA5), OpenStreetMap katkıcıları.

Hat verisi OpenStreetMap'ten alınmıştır ve herhangi bir kurumun resmî envanteri değildir.

## Teknik

Analiz: Google Earth Engine, Python (GeoPandas, Rasterio). Arayüz: Leaflet. Sunucu gerektirmeyen statik bir site.

## Hazırlayan

Selim Mirsat Gül · [GitHub](https://github.com/mirsatg)
