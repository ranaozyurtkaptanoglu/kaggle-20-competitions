# Mohs Hardness - Anlatım Kartı

**Problem:** Minerallerin atom özelliklerinden (ortalama atom ağırlığı, elektron sayısı, yoğunluk, elektronegatiflik, iyonlaşma enerjisi...) Mohs sertliğini (1-10) tahmin etmek. 10.407 mineralle öğrenip 6.939 minerali tahmin ediyoruz. Regresyon; yarışma metriği MedAE. Kaggle Playground S3E25.

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** Eksik veri yok; sertlik yarım puanlık adımlarda toplanmış (en sık 6,0, 5,5, 2,5). 60-77 mineralde ölçümlerin hepsi 0.
2. **Korelasyon ve grafiklerle inceledik:** Ağır atomlardan oluşan mineraller daha yumuşak; en güçlü ilişki ortalama atom ağırlığı ve elektron sayısında (0,40).
3. **Hocanın 3. gün regresyon `algo_test`'i (22 model) ile denemeler yaptık (tüm veriyle):**
   - A. Tüm sütunlar: HistGradientBoosting 0,467
   - B. Altın kural (5 sütun): 0,429
   - C. Sıfır ölçümlü satırlar çıkınca: CatBoost 0,468 (test de değiştiği için tam karşılaştırılamaz; finalde kullanmadık)
4. **Model seçtik:** Tüm sütunlarla HistGradientBoosting (R² 0,467, RMSE 1,20); bu veri boyutunda her çalıştırmada aynı sonucu veriyor.
5. **Modeli kaydettik, Kaggle dosyasını hazırladık:** Tahminler 1,52-10,04, ortalama 4,64.

**Neden bu model:** Hocanın regresyon `algo_test`'inde tüm sütunlarla ve altın kuralla birinci oldu.

**Önemli dersler:**
- Atom özellikleri sertliğin ancak yarısına yakınını açıklıyor.
- Korelasyonu zayıf görünen sütunlar da modele bilgi verebilir; altın kural her veride işe yaramaz.
- Regresyon modeli ölçeğin sınırlarını bilmez (10'u aşan tahmin).
