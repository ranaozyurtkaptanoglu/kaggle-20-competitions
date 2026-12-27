# Store Sales - Anlatım Kartı

**Problem:** Ekvador'daki Corporación Favorita market zincirinin 54 mağazasında 33 ürün grubunun 16-31 Ağustos 2017 satışlarını tahmin etmek. 2013-2017 arası 3 milyon satırlık günlük satış verisi var. Tarihli regresyon; yarışma metriği RMSLE.

**Adım adım ne yaptık (yalnızca dersteki kodlarla, Bike Sharing ödevindeki gibi):**
1. **Veriyi tanıdık:** Eksik veri yok; satırların önemli kısmı sıfır satış.
2. **Grafiklerle inceledik:** Satışlar yıllar içinde artıyor, yılbaşında sıfıra düşüyor. 2017'de en yoğun günler pazar ve cumartesi. Ürün grupları arasında çok büyük fark var; promosyon satışla en güçlü ilişkili sütun (0,58).
3. **Veriyi hazırladık:** Yalnızca 2017 verisini aldık; eğitim ve testi birleştirip tarihten ay, gün ve gün adı çıkardık, ürün grubunu LabelEncoder, gün adını get_dummies ile sayıya çevirdik.
4. **Hocanın 3. gün regresyon `algo_test`'i (22 model) ile denemeler yaptık (10.000'lik örnekte):**
   - A. Tüm sütunlar: CatBoost 0,891
   - B. Tarih sütunları olmadan: 0,844
   - C. Altın kural (yalnız promosyon): 0,38
5. **Model seçtik:** Tüm sütunlarla CatBoost, 2017 verisinin tamamıyla (R² 0,950, RMSE 304).
6. **Değişken önemine baktık:** Ürün grubu %37, promosyon %31, mağaza %27.
7. **Kaggle dosyasını hazırladık:** Negatif tahminleri `np.where` ile 0'a çektik.

**Neden bu model:** Hocanın regresyon `algo_test`'inde tüm sütunlarla birinci oldu ve her çalıştırmada aynı sonucu veriyor.

**Önemli dersler:**
- Korelasyonu düşük görünen tarih ve kategori sütunları ağaç modellerine yine de bilgi verebilir.
- Satışı sıfır olan satırlarda regresyon modeli negatif tahmin üretebilir; bunları 0'a çekmek gerekir.
- Geçmiş günlerin ortalamaları gibi zaman serisi yöntemleri derste olmadığı için kullanılmadı; skor eski sürümden düşük olabilir.
