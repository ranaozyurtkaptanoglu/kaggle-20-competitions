# Spaceship Titanic - Anlatım Kartı

**Problem:** 2912 yılında Spaceship Titanic bir uzay-zaman anomalisine çarpıyor, yolcuların yarısı başka bir boyuta ışınlanıyor. 8.693 yolcunun kaydından öğrenip 4.277 yolcunun ışınlanıp ışınlanmadığını tahmin etmek. Metrik: doğruluk (accuracy). Sürekli açık yarışma.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** 8.693 satır; gezegen, kriyo-uyku, kabin, varış yeri, yaş, VIP, beş harcama kalemi. Her sütunda yaklaşık %2 eksik var; hedef dengeli (%50,4 ışınlanmış).
2. **Grafiklerle ipuçlarını bulduk:** Kriyo-uykudakilerin %81,8'i ışınlanmış (uyanıklarda %32,9). Europa'lılar (%65,9) ve 13 yaş altı çocuklar (%70) daha çok ışınlanmış. Harcama yapmayanlar çoğunlukla ışınlanmış, çünkü uyuyan yolcu harcama yapamıyor.
3. **Eksikleri doldurduk:** Kategoriklerde mod, yaşta medyan, harcamalarda 0.
4. **Kabini parçaladık:** "B/0/P" biçimindeki kabinden güverte ve taraf çıkardık (hocanın kodlarında olmayan tek ek: str.split). B güvertesinde ışınlanma %73,4, E güvertesinde %35,7.
5. **Train ve testi birlikte hazırladık:** pd.concat ile birleştirip get_dummies uyguladık, hedefi boş olanları test olarak ayırdık.
6. **Toplam harcamayı denedik:** Skor değişmedi (0,7915 → 0,791); kullanmadık.
7. **Kabin bilgisini ekledik:** Skor 0,8024'e çıktı; en büyük kazanç.
8. **Modelleri karşılaştırdık (algo_test):** CatBoost 0,8035 ile birinci, GradientBoosting 0,8024. Boosting modelleri Logistic Regression'ı (0,7918) geçti.
9. **Final model:** Tüm veriyle CatBoost; en önemli özellikler spa, VR harcaması, kriyo-uyku, oda servisi, yemek. joblib ile kaydedildi.
10. **Kaggle'a gönderdik:** Skor 0,80009 (kendi tahminimiz 0,8035); sıra yaklaşık 1.634 / 2.374.

**Neden bu model:** Harcamalar ve kriyo-uyku arasındaki etkileşimleri boosting modelleri daha iyi yakalıyor; CatBoost kendi ölçümümüzde en iyisiydi ve test skoru beklentiyle örtüştü.

**Önemli ders:** Kendi ölçümümüz (0,8035) ile Kaggle skoru (0,8001) neredeyse aynı; büyük veride tahmin güvenilir. Üst sıralar yolcu grubu ve kabin numarası gibi metin işleme gerektiren özelliklerle ayrışıyor.
