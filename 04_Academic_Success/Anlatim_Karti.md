# Akademik Başarı - Anlatım Kartı

**Problem:** Öğrencilerin kayıt bilgileri, ailesi, ekonomik durumu ve ilk iki dönemdeki ders başarılarından mezun mu olacağını, okulu mu bırakacağını, yoksa hâlâ kayıtlı mı kalacağını tahmin etmek. Üç sınıflı sınıflandırma problemi. Metrik: doğruluk (accuracy).

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** 76.518 öğrenci, eksik veri yok, tüm sütunlar sayısal. %47 mezun, %33 okulu bırakmış, %20 hâlâ kayıtlı.
2. **Grafiklerle inceledik:** Okulu bırakanlar ikinci dönemde ortalama 1 ders geçmiş, mezunlar 6 ders. Harcı ödenmemiş öğrencilerin %94'ü okulu bırakmış; burslu öğrencilerin %82'si mezun olmuş.
3. **Veriyi hazırladık:** Sonuçları `map` ile sayıya çevirdik. GDP ve enflasyon sütunlarında negatif değerler olduğu için, hocanın `algo_test`'indeki MultinomialNB çalışabilsin diye denemelerde `MinMaxScaler` kullandık.
4. **Korelasyona baktık:** Hedefle en ilişkili sütunlar dönemlerde geçilen ders sayısı ve not ortalamaları.
5. **Hocanın `algo_test`'i ile denemeler yaptık:**
   - Tüm sütunlar, ölçekli: Gradient Boosting 0,831
   - Başarı oranı sütunları eklenince: değişiklik yok
   - Korelasyon altın kuralıyla 12 sütun: 0,823 (KNN ise iyileşti)
   - Bilgi taşımayan 3 sütun çıkarılınca: değişiklik yok
6. **Model seçtik:** Tüm sütunlarla Gradient Boosting (0,83). Ağaç modeli ölçeklemeden etkilenmediği için son modeli ölçeksiz veriyle kurduk.
7. **Sonucu inceledik:** Mezunları ve okulu bırakanları iyi ayırıyor; en zor grup hâlâ kayıtlı olanlar. Model ağırlıklı olarak ikinci dönemde geçilen ders sayısına bakıyor (`feature_importances_`).
8. **Modeli kaydettik, Kaggle dosyasını hazırladık.**

**Neden bu model:** Hocanın `algo_test`'inde her denemede en yüksek F1'i Gradient Boosting verdi.

**Önemli dersler:**
- Negatif değer içeren veride MultinomialNB çalışmaz; MinMaxScaler değerleri 0-1 arasına getirerek bunu çözer.
- İki uç grubun arasında kalan sınıf (hâlâ kayıtlı) her zaman en zor tahmin edilen sınıftır.
