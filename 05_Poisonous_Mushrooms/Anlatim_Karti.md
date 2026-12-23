# Poisonous Mushrooms - Anlatım Kartı

**Problem:** UCI mantar veri setinden yapay olarak üretilmiş 3,1 milyon mantarın şapka, solungaç, sap, halka, örtü, yaşam alanı ve mevsim bilgilerinden zehirli (p) mi yenilebilir (e) mi olduğunu tahmin etmek. 2,08 milyon test mantarı. Metrik: Matthews korelasyon katsayısı (MCC). Kaggle Playground S4E8.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** %54,7 zehirli, hedef dengeli. Bazı sütunların neredeyse tamamı boş (örtü tipi %95, spor izi rengi %91). Veri yapay olduğu için sütunlarda birkaç kez görülen anlamsız harfler var.
2. **Grafiklerle ipuçlarını bulduk:** Halka tipi "z" olanların %99,6'sı zehirli. Zehirli mantarlar daha küçük (medyan şapka 4,7'ye karşı 6,5). İlkbahar ve kışta zehirli oranı düşük.
3. **Eksikliğin bilgi taşıdığını gördük:** Spor izi rengi kayıtlı olanların %74'ü zehirli, boş olanların %53'ü.
4. **Hızlı denemek için 200 bin satırlık örneklem aldık.**
5. **Eksikleri işaretlemeyi denedik:** "yok" diye ayrı değer yapmak (0,9906) en sık değerle doldurmaktan (0,9893) iyi.
6. **Boş sütunları atmayı denedik:** Skor düştü (0,9902); tuttuk.
7. **get_dummies ile LabelEncoder'ı karşılaştırdık:** İkisi de 0,9906; get_dummies 281 sütun, LabelEncoder 20 sütun. Tam veri belleğe sığsın diye LabelEncoder.
8. **Modelleri karşılaştırdık (algo_test):** RandomForest 0,9912, CatBoost 0,9907, XGBoost 0,9906; doğrusal modeller LabelEncoder sayılarıyla çalışamadı (0,64).
9. **Tam veriyle XGBoost:** 0,9912'ye çıktı ve 3,1 milyon satırı saniyeler içinde öğrendi. Final model; joblib ile kaydedildi.
10. **Kaggle'a gönderdik:** Private 0,98233, public 0,98254 (MCC). Zirve 0,9851. Dosya 20 MB olduğu için Parquet biçiminde yüklendi.

**Neden bu model:** Tam veride en iyi skoru veren ve çok hızlı eğitilen model XGBoost'tu; örneklemdeki ilk üç model arasındaki fark binde birin altındaydı.

**Önemli ders:** Eksik veri bazen bir bilgidir; doldurmak yerine işaretlemek daha iyi sonuç verebilir. Veri büyüdükçe model nadir durumları da öğrenir.
