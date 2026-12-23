# Crab Age - Anlatım Kartı

**Problem:** Bir yengecin yaşını (ay) dış ölçümlerinden tahmin etmek. Elimizdeki bilgiler cinsiyet (erkek, dişi, yavru), uzunluk, çap, yükseklik ve dört ağırlık. 74.051 yengeçle öğrenip 49.368 yengeci tahmin ediyoruz. Metrik: MAE. Kaggle Playground S3E16, 1.431 takım. Yengeç çiftçiliğinde hasat zamanını belirlemek için kullanılıyor.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Eksik veri yok. Yaş 1 ile 29 ay arasında, ortalama 10.
2. **Grafiklerle hikâyeyi bulduk:** Yavruların ortalama yaşı 7,6 ay, yetişkinlerinki 11 civarında. En güçlü ilişki kabuk ağırlığıyla (0,66). Abalone'daki hikâyenin aynısı.
3. **Doğrusal modelle CatBoost'u karşılaştırdık:** Doğrusal 1,478, CatBoost 1,395. Abalone'nun kazananı burada da önde.
4. **Cinsiyet bilgisini atmayı denedik:** Hata 1,420'ye çıktı. 'Yavru' bilgisi küçük ama gerçek bir katkı yapıyor, bu yüzden tuttuk.
5. **Modelleri karşılaştırdık (algo_test):** CatBoost 1,395, XGBoost 1,413, GradientBoosting 1,416.
6. **Final model:** CatBoost. Modelin en çok baktığı bilgiler kabuk ağırlığı (%39) ve et ağırlığı (%26). Model joblib ile kaydedildi.
7. **Kaggle'a gönderdik:** Özel tablo 1,40654, açık tablo 1,40822 MAE. Birincinin skoru 1,33429.

**Neden bu model:** Kendi ölçümümüzde en düşük hatayı CatBoost verdi. Aynı yapıdaki Abalone verisinde de en iyisiydi.

**Önemli ders:** Benzer yapıdaki verilerde öğrendiklerimiz taşınabiliyor. Bu yüzden yeni bir yarışmaya başlarken benzer bir problemde neyin işe yaradığını hatırlamak zaman kazandırır.

**Geliştirme fikri (hocaya danışılacak):** Yaş tam sayı olduğu için tahminleri en yakın tam sayıya yuvarlamak (.round()) MAE'yi düşürebilir. Bu ek, Wine Quality'de onaylanmıştı ama bu yarışma için ayrıca sorulmalı.
