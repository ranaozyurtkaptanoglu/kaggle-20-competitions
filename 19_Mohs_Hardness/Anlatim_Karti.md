# Mohs Hardness - Anlatım Kartı

**Problem:** Bir mineralin Mohs sertliğini (1 talk, 10 elmas) kimyasal bileşiminden hesaplanan atom özelliklerinden tahmin etmek. Bu özellikler elektron sayısı, yoğunluk, atom ağırlığı, iyonlaşma enerjisi, elektronegatiflik ve atom yarıçapları. 10.407 mineralle öğrenip 6.939 minerali tahmin ediyoruz. Metrik: ortanca mutlak hata (MedAE). Kaggle Playground S3E25, 1.633 takım.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Eksik veri yok. Sertlik değerleri belli noktalarda toplanmış (6,0, 5,5, 2,5), çünkü ölçek yarım puanlık adımlarla ölçülüyor.
2. **Grafiklerle hikâyeyi bulduk:** Ağır atomlardan oluşan mineraller daha yumuşak. Ortalama elektron sayısı 20'nin altındakilerin ortanca sertliği 5,5, 30'un üstündekilerin 2,5. Elektronlarını sıkı tutan atomlar (yüksek elektronegatiflik) daha sert mineraller yapıyor.
3. **Doğrusal modelle ağaç modelini karşılaştırdık:** Doğrusal 1,18, RandomForest 0,91. İlişki doğrusal değil.
4. **KNN'de ölçeklemeyi denedik:** Hata 1,062'den 0,998'e indi. Uzaklığa dayanan modellerde büyük sayılı sütunlar baskın çıkıyor; ölçekleme bunu düzeltiyor.
5. **Modelleri karşılaştırdık (algo_test, MAE ile):** CatBoost 0,903, ExtraTrees ve RandomForest yaklaşık 0,914. Yarışmanın kendi ölçüsü MedAE ile bakınca da sıralama değişmedi.
6. **Final model:** CatBoost. Model tek bir sütuna değil, birçok atom özelliğine dengeli biçimde bakıyor (iyonlaşma enerjisi %14, değerlik elektronu %12). Model joblib ile kaydedildi.
7. **Kaggle'a gönderdik:** Özel tablo 0,64108, açık tablo 0,64068 MedAE.

**Neden bu model:** Hem MAE'de hem de yarışmanın ölçüsü MedAE'de en iyi sonucu CatBoost verdi.

**Önemli ders:** Yarışmanın ölçüsü öğrendiğimiz kodlarda yoksa, benzer bir ölçüyle (burada MAE) de doğru modeli seçebiliriz. Ancak iki ölçünün aynı sıralamayı verdiğini kontrol etmek gerekir.
