# Flood Prediction - Anlatım Kartı

**Problem:** Bir bölgede sel olasılığını 20 risk faktöründen (muson şiddeti, baraj kalitesi, ormansızlaşma, şehirleşme...) tahmin etmek. 1.117.957 bölgeyle öğrenip 745.305 bölgeyi tahmin ediyoruz. Regresyon; metrik R². Kaggle Playground S4E5.

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** Eksik veri yok; sel olasılığı dar bir aralıkta (0,285-0,725, ortalama 0,504).
2. **Korelasyonla hikâyeyi bulduk:** 20 faktörün hepsi sel olasılığıyla neredeyse aynı güçte (0,18-0,19) ilişkili. Sütunlarla hesap yaparak bir döngüyle toplamı ekledik: toplamın ilişkisi 0,919.
3. **Hocanın 3. gün regresyon `algo_test`'i (22 model) ile denemeler yaptık:** Veri çok büyük olduğu için `sample` ile 10.000'lik örnekte.
   - A. Yalnız 20 faktör: doğrusal regresyon birinci (0,841); ağaç modelleri toplamı kuramıyor
   - B. 20 faktör + toplam: Gradient Boosting 0,861
   - C. Altın kural hiçbir sütun seçmiyor (faktörler 0,20 altı, toplam 0,90 üstü); yalnız toplamla 0,863
4. **Model seçtik:** 20 faktör + toplamla Gradient Boosting, tüm veriyle (R² 0,866, RMSE 0,019).
5. **Değişken önemine baktık:** Kararın %99,9'u toplamda; yani B ile C pratikte aynı model.
6. **Modeli kaydettik, Kaggle dosyasını hazırladık** (testte de aynı toplam döngüsü). Tahminler 0,331-0,699.

**Neden bu model:** Toplam sütunuyla hocanın `algo_test`'inde birinci oldu.

**Önemli dersler:**
- Bir doğrusal model bazen ağaç modellerini geçebilir: hedef sütunların toplamıysa doğrusal model bunu zaten yapıyor.
- Doğru sütunu hesaplayıp eklemek (toplam) model seçmekten daha çok fark yaratıyor.
- Altın kural bazı verilerde hiçbir sütun seçmeyebilir.
