# Store Sales Time Series Forecasting - Anlatım Kartı

**Problem:** Ekvador'daki Favorita market zincirinin 54 mağazasında 33 ürün grubunun 16 günlük (16-31 Ağustos 2017) günlük satışını tahmin etmek. 2013'ten bu yana yaklaşık 3 milyon satırlık geçmiş satış var. Metrik: RMSLE. Sürekli açık bir başlangıç yarışması.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Satırların %31'inde satış sıfır, çünkü bazı mağazalar bazı ürünleri hiç satmıyor. Ürün grupları arasında çok büyük farklar var: temel gıda günde 3.777 birim, kitap 0,07 birim.
2. **Grafiklerle hikâyeyi bulduk:** Satışlar yıllar içinde artıyor ve yılbaşında sıfıra düşüyor. Hafta sonu satışlar hafta içinin yaklaşık 1,3 katı.
3. **Geçmişten özellikler ürettik:** Her mağaza-ürün grubu için son 14 günün ortalamasını, son 8 haftada haftanın gününe göre ortalamayı ve bunların birleşimini (groupby ve merge ile) hesapladık.
4. **Zamana göre kontrol yaptık:** Son 16 günü ayırdık ve ortalamaları yalnızca öncesinden hesapladık. Basit ortalama 320, haftanın günüyle düzeltilmiş ortalama 298 RMSE verdi.
5. **Ağaç modellerini denedik:** XGBoost ve RandomForest neredeyse aynı RMSE'yi verdi (292). Ama XGBoost 1.815 negatif satış tahmin etti; RandomForest hiç etmedi.
6. **Final model:** RandomForest. Testten hemen önceki 16 günle eğitildi. Kararın %63'ü haftanın gününe göre ortalamaya dayanıyor. Model sıkıştırılarak joblib ile kaydedildi.
7. **Kaggle'a gönderdik:** 0,51599 RMSLE.

**Neden bu model:** RMSLE negatif tahminleri ağır cezalandırdığı için, aynı hatayı verip negatif tahmin üretmeyen RandomForest daha güvenli bir seçimdi. Bu, Bike Sharing'de öğrendiğimiz dersin aynısı.

**Önemli ders:** Zaman serisinde kontrol zamana göre yapılmalı: geçmişle eğitip geleceği tahmin etmeliyiz. En güçlü bilgi çoğu zaman her serinin kendi yakın geçmişidir.

**Geliştirme fikri (hocaya danışılacak):** Birden çok geçmiş pencereyi üst üste koyup daha çok eğitim verisi üretmek, tatil ve petrol fiyatı dosyalarını eklemek ve hedefin logaritmasıyla eğitmek skoru iyileştirebilir. Bunların bir kısmı hocanın kodlarının dışında kalıyor.
