# Abalone - Anlatım Kartı

**Problem:** Abalone deniz salyangozunun yaşını (kabuk halka sayısı), kabuğu kesip mikroskopla saymak yerine dışarıdan ölçülebilen özelliklerden tahmin etmek: cinsiyet (erkek, dişi, yavru), uzunluk, çap, yükseklik ve dört ağırlık. 90.615 salyangozla öğrenip 60.411'ini tahmin ediyoruz. Metrik: RMSLE. Kaggle Playground S4E4.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Eksik veri yok. Halka sayısı 1-29 arası, ortalama 9,7.
2. **Grafiklerle ipuçlarını bulduk:** Yavruların ortalama halka sayısı 7,5, yetişkinlerinki 11 civarında. En güçlü ilişki kabuk ağırlığıyla (0,69): yaşlandıkça kabuk kalınlaşıyor. Aynı ağırlıkta farklı yaşlar olduğu için hatanın bir kısmı kaçınılmaz.
3. **Cinsiyeti get_dummies ile sayıya çevirdik.**
4. **Ölçeklemeyi denedik:** Doğrusal regresyonda hiç fark yok (1,9861). Logistic Regression'ın aksine doğrusal regresyon katsayıları ölçeğe göre kendini ayarlıyor.
5. **Kabuk oranı eklemeyi denedik:** Hata arttı (1,8502 → 1,8546); kullanmadık.
6. **Modelleri karşılaştırdık (algo_test):** CatBoost 1,8261, XGBoost 1,8502, RandomForest 1,8787. Doğrusal modeller 1'in altında tahminler verdi, ağaç modelleri vermedi.
7. **Final model:** Tüm veriyle CatBoost; en önemli özellikler kabuk ağırlığı (%45) ve et ağırlığı (%25). joblib ile kaydedildi.
8. **Kaggle'a gönderdik:** Private 0,14783, public 0,14796 (RMSLE). Zirve yaklaşık 0,1437.

**Neden bu model:** CatBoost hem RMSE'de hem de kendi RMSLE kontrolümüzde en iyisiydi ve hiç mantıksız tahmin üretmedi.

**Önemli ders:** Ölçekleme her model için gerekli değil; adım adım öğrenen modellerde (Logistic Regression, KNN) önemli, doğrusal regresyonda ve ağaçlarda etkisiz. Tahminlerin mantıklı aralıkta olup olmadığını kontrol etmek gerekir.
