# Akıllı Gezgin Asistanı

**Makine Öğrenmesi ile Uçak Bileti Fiyatlarının Tahmini**

R ile Veri Bilimi (VBA 3211, Güz 2026) dersi dönem projesi – Beste Söyler (2544001020)

## Araştırma sorusu

Uçuşa kalan gün sayısı, uçuş süresi ve havayolu firmasına göre bilet fiyatı R ve regresyon yöntemleriyle
ne ölçüde doğru tahmin edilebilir?

**Hipotez:** Uçuşa kalan gün sayısı azaldıkça bilet fiyatı artar.

## Veri seti

Kaggle – [Flight Price Prediction](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction)
(`Clean_Dataset.csv`, yaklaşık 300 bin uçuş).

Veri dosyası depoya eklenmemiştir. Kaggle'dan indirip `data/` klasörüne koyun:

    data/Clean_Dataset.csv

## Çalıştırma

1. `akilli-gezgin-asistani.Rproj` dosyasını RStudio ile açın.
2. `akilli_gezgin_asistani.Rmd` dosyasını açıp **Knit** düğmesine basın.
   Gerekli paketler (tidyverse, ranger, car, lmtest, knitr, scales) eksikse otomatik kurulur.
3. Sonuç `akilli_gezgin_asistani.html` olarak oluşur.

## Proje içeriği

1. Araştırma sorunu ve hipotezler
2. Veri hazırlama (eksik ve tekrarlanan değer kontrolü)
3. Keşifsel veri analizi: tanımlayıcı istatistikler, histogramlar, kutu grafikleri
4. Hipotez testleri (Spearman korelasyonu, Kruskal-Wallis)
5. Aykırı gözlemler (IQR yöntemi) ve karşılaştırma tabloları
6. Modeller: çoklu doğrusal regresyon (log fiyat) ve rastgele orman, %80 eğitim / %20 test
7. Regresyon varsayımlarının kontrolü
8. Değerlendirme metrikleri: RMSE, MAE, MAPE, R²
9. Sonuç ve iyileştirme önerileri
