# Mercedes-Benz Test Süresi - Anlatım Kartı

**Problem:** Mercedes-Benz araçlarının gizlenmiş donanım bilgilerinden (X0-X385) test bankosunda ne kadar kalacağını (saniye) tahmin etmek. Regresyon problemi. Metrik: R².

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** 4.209 araç, 378 sütun, eksik veri yok. Test süresi ortalama 101 saniye; birkaç uç değer var (en uzun 265 saniye). 12 sütun her araçta aynı; bunları çıkardık.
2. **Grafiklerle inceledik:** X0'a göre ortalama süre 76 ile 152 saniye arasında değişiyor. X314 ve X261 gibi bazı donanımlar test süresiyle güçlü ilişkili.
3. **Veriyi hazırladık:** Eğitim ve testi `pd.concat` ile birleştirip harfli sütunları `LabelEncoder` ile sayıya çevirdik. Ardından derste öğrendiğimiz `full`/`empty` yöntemiyle veriyi yeniden ayırdık.
4. **Hocanın 3. gün regresyon `algo_test`'i (22 model) ile denemeler yaptık:**
   - LabelEncoder ile: Gradient Boosting R² 0,587
   - get_dummies ile: doğrusal OMP 0,596, Gradient Boosting düştü
   - Derste ev fiyatında kullandığımız `quantile(q=.98)` ile uç değerler atılınca: Gradient Boosting 0,683
5. **Model seçtik:** Uç değerler atılmış, LabelEncoder'lı veriyle Gradient Boosting (RMSE 6,4 saniye).
6. **Sonucu inceledik:** Model en çok X314'e bakıyor (%61) (`feature_importances_`).
7. **Modeli kaydettik, Kaggle dosyasını hazırladık.**

**Neden bu model:** Hocanın regresyon `algo_test`'inde en yüksek R²'yi Gradient Boosting verdi.

**Önemli dersler:**
- Ağaç modelleri için harfli sütunu tek sütunda tutmak (LabelEncoder) daha iyi; doğrusal modeller get_dummies'i seviyor.
- Uç değerleri atmak eğitimi sadeleştirir; ama test bölümünden de atıldığında skor olduğundan iyi görünebilir.
