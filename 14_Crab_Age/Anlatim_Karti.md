# Crab Age - Anlatım Kartı

**Problem:** Yengeçlerin cinsiyeti, boyutları ve ağırlıklarından yaşını (ay) tahmin etmek. 74.051 yengeçle öğrenip 49.368 yengeci tahmin ediyoruz. Regresyon problemi; yarışma metriği MAE. Kaggle Playground S3E16. Veri yapısı Abalone ödevine çok benziyor.

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** Eksik veri yok; yaş 1-29 ay, ortalama 10.
2. **Grafiklerle inceledik:** Yavruların ortalama yaşı 7,6 ay; dişi ve erkekler 11 civarında. Tüm ölçümler yaşla ilişkili, en güçlüsü kabuk ağırlığı (0,66). İlişki düz bir çizgi değil.
3. **Veriyi hazırladık:** Cinsiyeti `get_dummies` ile sayıya çevirdik.
4. **Hocanın 3. gün regresyon `algo_test`'i (22 model) ile denemeler yaptık:** Veri büyük olduğu için karşılaştırmayı `sample` ile 10.000'lik örnekte yaptık.
   - A. Tüm sütunlar: Gradient Boosting ve MLP başa baş (~0,575)
   - B. Kabuk oranı eklenince: değişiklik yok
   - C. Cinsiyet çıkarılınca: 0,565'e düştü
5. **Model seçtik:** Tüm sütunlarla Gradient Boosting, tüm veriyle eğitildi (R² 0,583, RMSE 2,06 ay). MLP bazı çalıştırmalarda binde birkaç önde, ama skoru çalıştırmaya göre değişiyor; Gradient Boosting her çalıştırmada aynı.
6. **Değişken önemine baktık:** Kabuk ağırlığı %74, et ağırlığı %12, yükseklik %7.
7. **Modeli kaydettik, Kaggle dosyasını hazırladık:** Tahminler 4,3-19,0 ay, ortalama 10,0.

**Neden bu model:** Hocanın regresyon `algo_test`'inde her denemede ilk ikide, skoru kararlı ve değişken önemini gösterebiliyor.

**Önemli dersler:**
- Aynı yapıdaki veride aynı hikâye tekrar ediyor: yaşı en iyi kabuk ağırlığı söylüyor.
- Yaşlı yengeçlerde tahmin düşük kalıyor; model tahminleri ortaya doğru topluyor.
- Skorları binde birler düzeyinde yakın modellerde seçimi kararlı olana göre yapmak daha güvenli.
