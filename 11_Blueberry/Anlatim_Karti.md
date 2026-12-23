# Wild Blueberry Yield - Anlatım Kartı

**Problem:** Yaban mersini tarlasının verimini tahmin etmek. Elimizdeki bilgiler bitki kümesi büyüklüğü, dört arı türünün yoğunluğu, çiçeklenme dönemindeki sıcaklıklar, yağmurlu gün sayısı ve meyve ölçümleri (meyve tutumu, meyve kütlesi, tohum sayısı). 15.289 tarlayla öğrenip 10.194 tarlayı tahmin ediyoruz. Metrik: MAE (ortalama mutlak hata). Kaggle Playground S3E14.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Eksik veri yok. Sütunların çoğu az sayıda değer alıyor, yani veri birkaç deney ayarından türetilmiş.
2. **Grafiklerle hikâyeyi bulduk:** Verimle en güçlü ilişki meyve tutumunda (0,886): çiçeklerin ne kadarı meyveye dönüştüyse verim o kadar yüksek. Yağmurlu gün sayısı 1 olan tarlaların ortalama verimi 6.867, 34 olanlarınki 5.102. Yağmurda arılar uçmuyor, tozlaşma azalıyor.
3. **Basit modeli denedik:** Doğrusal regresyon 370,61 MAE verdi, GradientBoosting 354,55. Fark küçük, çünkü verimi büyük ölçüde tek bir sütun belirliyor.
4. **Kopya sütunları atmayı denedik:** Altı sıcaklık sütunu birbirinin neredeyse aynısı. Beşini atınca sonuç neredeyse hiç değişmedi (355,23), bu yüzden tüm sütunlarla devam ettik.
5. **Modelleri karşılaştırdık (algo_test):** GradientBoosting 354,55, CatBoost 356,32, RandomForest yaklaşık 367.
6. **Final model:** GradientBoosting. Kararın %71'i meyve tutumuna, %27'si tohum sayısına dayanıyor. Model joblib ile kaydedildi.
7. **Kaggle'a gönderdik:** Özel tablo 347,28, açık tablo 355,47 MAE. Zirve 327,39.

**Neden bu model:** Kendi ölçümümüzde en düşük hatayı GradientBoosting verdi. Yağmur ve arı sayısı gibi sütunlardaki eşik etkilerini doğrusal modelden daha iyi yakalıyor.

**Önemli ders:** Verinin bir sütunla neredeyse düz bir ilişkisi varsa, basit bir doğrusal model bile güçlü bir başlangıç noktasıdır. Ağaç modelleri birbirinin kopyası olan sütunlardan zarar görmez.

**Geliştirme fikri (hocaya danışılacak):** GradientBoosting'i doğrudan MAE'ye göre eğitmek (`loss='absolute_error'`) kendi ölçümümüzde hatayı 354,55'ten 349,54'e indirdi. Bu, hocanın kodlarında olmayan bir ayar.
