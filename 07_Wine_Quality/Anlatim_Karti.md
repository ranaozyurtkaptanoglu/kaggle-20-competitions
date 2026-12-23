# Wine Quality - Anlatım Kartı

**Problem:** Kırmızı şarap veri setinden yapay üretilmiş kimyasal ölçümlerden (asitlik, şeker, kükürt dioksit, yoğunluk, pH, sülfat, alkol) şarabın 3 ile 8 arasındaki kalite puanını tahmin etmek. 2.056 şarap ile öğrenip 1.372 şarabı tahmin ediyoruz. Metrik: quadratic weighted kappa (QWK). Kaggle Playground S3E5.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Eksik veri yok. Şarapların çoğu 5 ve 6 puan; 3 ve 8 puan çok nadir (12 ve 39).
2. **Grafiklerle ipuçlarını bulduk:** Kaliteyi en çok alkol (korelasyon 0,48) ve sülfat (0,37) artırıyor, uçucu asitlik düşürüyor. 5 puanlı şarapların medyan alkolü 9,6, 8 puanlıların 11,4.
3. **Sınıflandırma ile regresyonu karşılaştırdık:** Aynı model (GradientBoosting) sınıflandırmada QWK 0,48, sayı tahmin edip yuvarlayınca 0,5144. Regresyon puanların sırasını öğreniyor.
4. **Ölçünün önemini gördük:** Logistic Regression'ın doğruluğu en yüksek (0,58) ama QWK'sı en düşüklerden (0,42). Sadece doğruluğa bakarsak yanlış modeli seçerdik.
5. **Alkol×sülfat çarpımını denedik:** QWK düştü (0,5089); kullanmadık.
6. **Regresyon modellerini karşılaştırdık (algo_test, QWK ile):** GradientBoosting 0,5144, RandomForest 0,4864, CatBoost 0,4766.
7. **Final model:** Tüm veriyle GradientBoosting regresyon; en önemli özellikler alkol (%48) ve sülfat (%28). joblib ile kaydedildi.
8. **Kaggle'a gönderdik:** Private 0,51832, public 0,49400. Kendi tahminimiz 0,5144.

**Hocanın kodlarına ek (onaylı):** `cohen_kappa_score(weights='quadratic')` ile yarışmanın kendi ölçüsü; `.round()` ile tahmini tam sayıya yuvarlama.

**Neden bu model:** Yarışmanın kendi ölçüsünde (QWK) açık ara en iyisi GradientBoosting regresyondu.

**Önemli ders:** Modeli yarışmanın kendi ölçüsüyle seçmek gerekir. Sıralı hedeflerde (puan, derece) sayı tahmin edip yuvarlamak, sınıflandırmadan daha iyi sonuç verebilir.
