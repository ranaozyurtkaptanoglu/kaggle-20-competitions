# Used Car Prices - Anlatım Kartı

**Problem:** İkinci el bir arabanın fiyatını tahmin etmek. Elimizdeki bilgiler marka, model, model yılı, kilometre, yakıt türü, motor (metin), vites, dış ve iç renk, kaza kaydı ve temiz tapu. 188.533 arabayla öğrenip 125.690 arabanın fiyatını tahmin ediyoruz. Metrik: RMSE. Kaggle Playground S4E9.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Yakıt türü, kaza kaydı ve temiz tapu sütunlarında eksik değer var. Ortanca fiyat 30.825 dolar, ama en pahalı araba 2,95 milyon: birkaç uç fiyat RMSE'yi çok etkiliyor.
2. **Grafiklerle hikâyeyi bulduk:** 2000 model arabaların ortanca fiyatı 9.100, 2023 modellerinki 75.500 dolar. Kaza kaydı fiyatı neredeyse yarıya indiriyor (18.000'e karşı 35.000).
3. **Metin sütunlarını sayıya çevirdik:** Eksikleri 'yok' diye işaretledik, sonra LabelEncoder kullandık. Model ve motor sütunlarında binden fazla farklı değer olduğu için get_dummies yerine LabelEncoder daha pratik.
4. **Renk sütunlarını atmayı denedik:** Hata biraz arttı (72.957'den 73.007'ye), bu yüzden renkleri tuttuk.
5. **Çok pahalı arabaları eğitimden atmayı denedik:** Kazanç çok küçük çıktı (72.921). Bu arabalar gerçek ve testte de var, o yüzden atmadık.
6. **Modelleri karşılaştırdık (algo_test):** GradientBoosting 72.957, CatBoost 73.288. DecisionTree ezber yapıp çok kötü sonuç verdi (yaklaşık 113.700).
7. **Final model:** GradientBoosting. Modelin en çok baktığı bilgiler kilometre (%63), motor (%17) ve model yılı (%9). Model joblib ile kaydedildi.
8. **Kaggle'a gönderdik:** Özel tablo 63.597, açık tablo 72.786 RMSE. Özel tablonun birincisi 62.917, ellincisi 63.041.

**Neden bu model:** Kendi ölçümümüzde en düşük hatayı GradientBoosting verdi ve hiç negatif fiyat tahmini üretmedi.

**Önemli ders:** RMSE birkaç uç değere çok duyarlı. Aynı model iki liderlik tablosunda çok farklı skorlar aldı, çünkü pahalı arabaların hangi tabloya düştüğü skoru belirliyor. Gerçek uç değerleri veriden atmak işe yaramıyor.

**Geliştirme fikri (hocaya danışılacak):** Motor metninden beygir gücünü ve litre değerini ayrı sayı sütunları olarak çıkarmak (str.extract) genelde fiyat tahminini iyileştirir. Bu, hocanın kodlarında olmayan bir metin işleme adımı.
