# Academic Success - Anlatım Kartı

**Problem:** Portekiz'deki bir yükseköğretim kurumunun kayıtlarından türetilen veriyle her öğrencinin mezun mu olacağını (Graduate), okulu mu bırakacağını (Dropout) yoksa hâlâ kayıtlı mı kalacağını (Enrolled) tahmin etmek. 76.518 öğrenciden öğrenip 51.012 öğrenciyi tahmin ediyoruz. Metrik: doğruluk (accuracy). Kaggle Playground S4E6.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Başvuru bilgileri, aile eğitimi ve mesleği, burs ve harç durumu, ilk iki dönemin ders başarısı, ekonomik göstergeler. Eksik veri yok, tüm sütunlar sayısal. Öğrencilerin %47,4'ü mezun, %33,1'i bırakmış, %19,5'i kayıtlı.
2. **Grafiklerle ipuçlarını bulduk:** Okulu bırakanlar 2. dönemde ortalama 1,1 ders geçmiş (not ortalaması 3,8), mezunlar 6 ders (13,0). Giriş puanları birbirine yakın; başarıyı üniversitedeki ilk dönemler belirliyor.
3. **Ekonomik etkenlere baktık:** Harcı ödenmemiş öğrencilerin %93,9'u okulu bırakmış, borçluların %76,5'i bırakmış, burslularınsa %82,4'ü mezun olmuş.
4. **Ölçeklemeyi denedik:** Logistic Regression ölçeksiz 0,7365, MinMaxScaler ile 0,8175; sütunların aralıkları çok farklı.
5. **Başarı oranı eklemeyi denedik:** Geçilen / alınan ders oranı XGBoost'u 0,8321'den 0,8305'e düşürdü; model bu bilgiyi zaten görüyor, kullanmadık.
6. **Modelleri karşılaştırdık (algo_test):** Doğrusal modellere ölçekli veri, ağaç modellerine ham veri verdik. CatBoost 0,8322, XGBoost 0,8321, GradientBoosting 0,8275, ölçekli Logistic Regression 0,8175.
7. **Final model:** Tüm veriyle CatBoost; en önemli bilgi 2. dönemde geçilen ders sayısı (%19), ardından 2. dönem not ortalaması ve 1. dönemde geçilen ders sayısı. joblib ile kaydedildi.
8. **Kaggle'a gönderdik:** Private 0,83506, public 0,83395 (kendi tahminimiz 0,8322). Zirve 0,8404, 50. sıra 0,8381.

**Neden bu model:** CatBoost kendi ölçümümüzde en iyisiydi, hazırlık gerektirmedi ve Kaggle skoru beklentiyle örtüştü.

**Önemli ders:** Yeni özellik eklemek her zaman iyileştirmez; önce deneyip ölçmek gerekir. Büyük veride kendi ölçümümüz Kaggle skorunu çok iyi tahmin etti. Yalnızca dersteki modellerle zirvenin yaklaşık 0,005 altındayız.
