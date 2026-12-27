# Wild Blueberry Yield - Anlatım Kartı

**Problem:** Yaban mersini tarlasının verimini tahmin etmek. Elimizde bitki kümesi büyüklüğü, dört arı türünün yoğunluğu, çiçeklenme dönemindeki sıcaklıklar, yağmurlu gün sayısı ve meyve ölçümleri (meyve tutumu, meyve kütlesi, tohum sayısı) var. 15.289 tarlayla öğrenip 10.194 tarlayı tahmin ediyoruz. Regresyon problemi; yarışma metriği MAE. Kaggle Playground S3E14.

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** Eksik veri yok. Sütunların çoğu az sayıda değer alıyor; veri birkaç deney ayarından üretilmiş. Verim ortalaması 6.025.
2. **Korelasyon ve grafiklerle inceledik:** Verimle en güçlü ilişki meyve tutumunda (0,886), sonra tohum (0,869) ve meyve kütlesinde (0,826). Altı sıcaklık sütunu ve iki yağmur sütunu birbirinin kopyası. Yağmurlu gün 1 olan tarlaların ortalama verimi 6.867, 26 olanlarınki 4.306.
3. **Hocanın 3. gün regresyon `algo_test`'i (22 model) ile denemeler yaptık:**
   - A. Tüm sütunlar: Gradient Boosting 0,825; HistGradientBoosting ve CatBoost çok yakın; düz doğrusal regresyon 0,810
   - B. Kopya sütunlar çıkarılınca: 0,825, değişiklik yok
   - C. Altın kural (6 sütun): 0,823
4. **Model seçtik:** Tüm sütunlarla Gradient Boosting (R² 0,825, RMSE 555). İlk üç model arasındaki fark binde 3'ten az ve çalıştırmadan çalıştırmaya sıralama değişebiliyor; Gradient Boosting her denemede ilk üçte ve her çalıştırmada aynı skorda.
5. **Değişken önemine baktık:** Kararın %66'sı meyve tutumuna, %32'si tohum sayısına dayanıyor.
6. **Modeli kaydettik, Kaggle dosyasını hazırladık:** Tahminler 2.267-8.694 arasında, ortalama 6.009.

**Neden bu model:** Hocanın regresyon `algo_test`'inde en üstteki modellerden biri ve skoru kararlı; ayrıca hangi sütunun ne kadar önemli olduğunu gösterebiliyor.

**Önemli dersler:**
- Verimi neredeyse tek bir sütun belirliyorsa basit doğrusal model bile güçlü bir başlangıç noktasıdır.
- Ağaç modelleri birbirinin kopyası olan sütunlardan zarar görmez.
- Modellerin skorları binde birler düzeyinde yakınsa, "birinci" model çalıştırmadan çalıştırmaya değişebilir; seçimi kararlı olana göre yapmak daha güvenli.
