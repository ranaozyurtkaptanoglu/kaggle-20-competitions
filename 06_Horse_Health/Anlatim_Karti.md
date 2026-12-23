# Horse Health - Anlatım Kartı

**Problem:** Kolik şikâyetiyle veteriner hastanesine getirilen atların muayene ve tahlil kayıtlarından (yapay üretilmiş) atın yaşayacağını, öleceğini ya da uyutulacağını tahmin etmek. 1.235 at ile öğrenip 824 atı tahmin ediyoruz. Metrik: micro F1 (doğrulukla aynı). Kaggle Playground S3E22.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Atların %46,5'i yaşamış, %33,2'si ölmüş, %20,3'ü uyutulmuş. Eksikler metin sütunlarında.
2. **Grafiklerle ipuçlarını bulduk:** Uyanık, ağrısız atların %95'i yaşamış, aşırı ağrısı olanların %18'i. Yavruların %72'si ölmüş. Karın sıvısı berrak olanların %74'ü, kanlı olanların %30'u yaşamış. Soğuk bacaklar şok işareti.
3. **Train ve testi birlikte hazırladık:** Testte eğitimde olmayan bir ağrı değeri vardı; pd.concat ile birleştirip get_dummies uyguladık.
4. **Eksikleri işaretlemeyi denedik:** "yok" değeri (0,7417) en sık değerle doldurmaktan (0,7401) iyi.
5. **Hastane numarasını atmayı denedik:** Skor az düştü (0,7409); tuttuk.
6. **Ölçeklemeyi denedik:** Logistic Regression ölçeksiz 0,5619, ölçekli 0,7020.
7. **Modelleri karşılaştırdık (algo_test, 5 bölme):** XGBoost 0,7417, CatBoost 0,7352, GradientBoosting 0,7312.
8. **Final model:** Tüm veriyle XGBoost; en önemli bilgiler cerrahi lezyon ve ağrı düzeyi. joblib ile kaydedildi.
9. **Kaggle'a gönderdik:** Private 0,73636, public 0,79268. Kendi tahminimiz 0,7417.

**Neden bu model:** XGBoost kendi 5 bölmeli ölçümümüzde açık ara en iyisiydi.

**Önemli ders:** Küçük veride public ve private skorlar çok oynayabilir (0,79'a karşı 0,74). Kendi 5 bölmeli ölçümümüz nihai private skoru neredeyse birebir tahmin etti; bu yüzden tek bir bölmeye ya da public skora değil, çok bölmeli ortalamaya güvenmek gerekiyor.
