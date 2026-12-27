# Used Car Prices - Anlatım Kartı

**Problem:** İkinci el bir arabanın fiyatını tahmin etmek. Elimizde marka, model, model yılı, kilometre, yakıt türü, motor (metin), vites, dış ve iç renk, kaza kaydı ve temiz tapu var. 188.533 arabayla öğrenip 125.690 arabanın fiyatını tahmin ediyoruz. Regresyon problemi; yarışma metriği RMSE. Kaggle Playground S4E9.

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** Yakıt türü, kaza kaydı ve temiz tapuda eksik değer var. Ortanca fiyat 30.825 dolar, ama en pahalı araba 2,95 milyon: birkaç uç fiyat hatayı çok etkiliyor.
2. **Grafiklerle inceledik:** Yeni arabalar çok daha pahalı (2000 modeller ortalama 13.797, 2023 modeller 95.708 dolar). Kaza kaydı fiyatı neredeyse yarıya indiriyor (25.334'e karşı 49.025).
3. **Veriyi hazırladık:** Eksikleri 'yok' ile doldurduk; eğitim ve testi birleştirip LabelEncoder ile sayıya çevirdik.
4. **Hocanın 3. gün regresyon `algo_test`'i (22 model) ile denemeler yaptık:** Veri büyük olduğu için karşılaştırmayı `sample` ile 10.000'lik örnekte yaptık.
   - A. Tüm sütunlar: Gradient Boosting 0,19
   - B. Renkler çıkınca: 0,17-0,19; birinci model çalıştırmaya göre değişiyor
   - C. Altın kural (kilometre, model yılı, motor): Gradient Boosting 0,18
   - D. En pahalı %2 atılınca: 0,55; ama test de kolaylaştığı için yanıltıcı, finalde kullanmadık
5. **Model seçtik:** Tüm sütunlarla Gradient Boosting, tüm veriyle eğitildi (R² 0,164, RMSE 68.187 dolar).
6. **Değişken önemine baktık:** Kilometre %63, motor %16, model yılı %8.
7. **Modeli kaydettik, Kaggle dosyasını hazırladık:** Tahminler 1.943-501.304 dolar, ortalama 43.779; negatif tahmin yok.

**Neden bu model:** Hocanın regresyon `algo_test`'inde tüm sütunlarla ve altın kuralla birinci çıktı; değişken önemini de gösterebiliyor.

**Önemli dersler:**
- Birkaç çok pahalı araba hata ölçütlerini büyütüyor; R²'nin düşük olması bundan.
- Aykırıları atmak skoru yükseltse de test de kolaylaştığı için yanıltıcıdır; gerçek testte o arabalar da var.
- LabelEncoder sayılarının büyüklüğü anlamsız olduğu için marka ve modelin korelasyonu düşük görünür; ağaç modelleri yine de bu sütunları kullanabilir.
