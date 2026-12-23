# Sentiment Analysis on Movie Reviews - Anlatım Kartı

**Problem:** Rotten Tomatoes film eleştirilerinden alınıp küçük ifadelere bölünmüş metinlerin duygusunu 0 (çok olumsuz) ile 4 (çok olumlu) arasında tahmin etmek. 156.060 ifadeyle öğrenip 66.292 ifadeyi tahmin ediyoruz. Metrik: doğruluk. 861 takım.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Her cümle önce bütün olarak, sonra parçalarına bölünmüş hâlde veride yer alıyor. İfadelerin %51'i nötr, yani her şeye nötr demek bile %51 doğruluk getirir.
2. **Grafiklerle hikâyeyi bulduk:** Nötr ifadeler kısa (ortalama 5 kelime), güçlü duygu taşıyan ifadeler uzun (11-12 kelime). Tek kelimeler çoğunlukla duygu taşımıyor; duygu, kelimeler bir araya gelince ortaya çıkıyor.
3. **Kelime sayma ile TF-IDF'i karşılaştırdık:** Kelime sayma 0,6515, TF-IDF 0,6374 verdi. Kısa ifadelerde hangi kelimenin geçtiği daha önemli.
4. **İkili kelime gruplarını ekledik:** Doğruluk 0,6622'ye çıktı. 'not good' gibi olumsuzlamaları yakalıyor.
5. **Sınıflandırıcıları karşılaştırdık:** LogisticRegression 0,6622, RandomForest 0,6334, BernoulliNB 0,6018, DecisionTree 0,6007.
6. **Dürüst bir kontrol yaptık:** Test cümleleri eğitimdekilerden tamamen farklı. Cümle numarasına göre ayırınca doğruluk 0,5913'e düştü; rastgele bölme iyimser bir sonuç veriyordu.
7. **Final model:** CountVectorizer (tek ve ikili kelime) ile LogisticRegression, Pipeline içinde joblib ile kaydedildi. Yeni bir cümleyi doğrudan değerlendirebiliyor.
8. **Kaggle'a gönderdik:** 0,62288 doğruluk. Birincinin skoru 0,76526.

**Neden bu model:** Seyrek, çok sütunlu metin verisinde LogisticRegression hem en hızlı hem en başarılı modeldi.

**Önemli ders:** Kontrol yöntemi testin yapısını taklit etmeli. Aynı cümlenin parçaları hem eğitimde hem kontrolde olunca skor olduğundan yüksek görünüyor.

**Geliştirme fikri:** Zirvedeki takımlar kelime sırasını öğrenen derin öğrenme modelleri (LSTM gibi) kullandı. Hocamızın NLPWithDL defterindeki Keras yaklaşımı bir sonraki adım olabilir.
