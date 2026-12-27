# Şarap Kalitesi - Anlatım Kartı

**Problem:** Kırmızı şarapların kimyasal ölçümlerinden (asitlik, şeker, alkol, sülfat, kükürt) 3 ile 8 arasındaki kalite puanını tahmin etmek. Puanlar sıralı olduğu için hem sınıflandırma hem regresyon olarak ele alınabilir. Yarışma metriği: ağırlıklı kappa (QWK).

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** 2.056 şarap, eksik veri yok. Şarapların çoğu 5 ve 6 puanlı; 3 ve 8 çok nadir.
2. **Korelasyon ve grafikler:** Kaliteyi en çok alkol (0,48) ve sülfatlar (0,37) artırıyor; uçucu asitlik ve kükürt dioksit düşürüyor. Kalite arttıkça alkol düzenli olarak artıyor.
3. **Sınıflandırma (hocanın sınıflandırma `algo_test`'i):** Gradient Boosting doğruluk 0,57; nadir puanlar hiç tahmin edilemiyor.
4. **Regresyon (hocanın 3. gün regresyon `algo_test`'i, 22 model):** Gradient Boosting R² 0,28; korelasyon altın kuralıyla dört sütun seçilince biraz düştü.
5. **Karşılaştırma:** Regresyon tahminlerini en yakın tam puana yuvarlayınca doğruluk 0,58 oldu; sınıflandırmadan yüksek. Regresyon puanların sırasını kullandığı için yakın hataları daha az yapıyor.
6. **Model seçtik:** Tüm sütunlarla Gradient Boosting regresyonu, tahminler yuvarlanarak.
7. **Sonucu inceledik:** 5 ve 6 puanları iyi yakalanıyor; uç puanlar ortaya çekiliyor. Model en çok alkol ve sülfatlara bakıyor (`feature_importances_`).
8. **Modeli kaydettik, Kaggle dosyasını hazırladık.**

**Neden bu model:** Hocanın iki `algo_test`'i karşılaştırıldığında yuvarlanmış regresyon en yüksek doğruluğu verdi; sıralı puanlar için de daha uygun.

**Önemli dersler:**
- Sıralı sınıflarda (puan, seviye) regresyon + yuvarlama, sınıflandırmadan daha iyi sonuç verebilir.
- R²'nin düşük olması, ölçümlerin hedefin ancak bir kısmını açıkladığını gösterir.
