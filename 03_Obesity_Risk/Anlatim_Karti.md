# Obesity Risk - Anlatım Kartı

**Problem:** Meksika, Peru ve Kolombiya'dan derlenen anket verisiyle kişilerin yedi kilo seviyesinden (Zayıf, Normal, Fazla Kilolu I-II, Obez I-II-III) hangisinde olduğunu tahmin etmek. 20.758 kişiden öğrenip 13.840 kişiyi tahmin ediyoruz. Metrik: doğruluk (accuracy). Kaggle Playground S4E2.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Cinsiyet, yaş, boy, kilo, ailede fazla kilo öyküsü, yeme-içme, spor ve ulaşım alışkanlıkları. Hiç eksik veri yok; yedi seviye birbirine yakın sayıda.
2. **BMI ile hikâyeyi gördük:** Hocamızın derste gösterdiği kilo / boy² formülüyle seviyeler neredeyse kusursuz sıralanıyor: Zayıf 17,6'dan Obez III'te 41,8'e. Etiketler büyük ölçüde BMI'a göre konmuş.
3. **Cinsiyetin rolünü bulduk:** Obez II'deki 3.248 kişinin 3.240'ı erkek, Obez III'teki 4.046 kişinin 4.041'i kadın.
4. **Aile öyküsüne baktık:** Ailesinde fazla kilo öyküsü olmayanların %74'ü Zayıf ya da Normal; neredeyse hiçbiri Obez II-III değil.
5. **Train ve testi birlikte hazırladık:** Testte eğitimde olmayan bir değer vardı (alkolde "Always"); pd.concat ile birleştirip get_dummies uyguladık, hedefi boş olanları test olarak ayırdık.
6. **BMI eklemeyi denedik:** Basit model KNN'i 0,8487'den 0,8791'e çıkardı, güçlü model XGBoost'u değiştirmedi (0,9048 → 0,9029). Ağaç modelleri bu ilişkiyi kendisi buluyor; kullanmadık.
7. **Ölçeklemeyi denedik:** Logistic Regression ölçeksiz 0,6948, MinMaxScaler ile 0,8337.
8. **Modelleri karşılaştırdık (algo_test):** XGBoost 0,9048, CatBoost 0,9043, GradientBoosting 0,9037; üç boosting modeli neredeyse berabere.
9. **Final model:** Tüm veriyle XGBoost; en önemli özellikler cinsiyet (%31) ve kilo (%23). joblib ile kaydedildi.
10. **Kaggle'a gönderdik:** Private 0,90055, public 0,91112 (kendi tahminimiz 0,9048). Zirve 0,9116.

**Neden bu model:** Boy, kilo ve cinsiyet arasındaki etkileşimi boosting modelleri kendiliğinden yakalıyor; XGBoost kendi ölçümümüzde en iyisiydi ve hazırlık gerektirmedi.

**Önemli ders:** Güçlü modele hazır özellik (BMI) vermek her zaman işe yaramaz; asıl basit modellere yarar. Public skor zirveye çok yakın olsa da nihai sıralamayı belirleyen private skor daha düşük çıktı; bu yüzden kendi bölmeli ölçümümüze güvenmek önemli.
