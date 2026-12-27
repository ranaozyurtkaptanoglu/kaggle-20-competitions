# Abalone (Deniz Salyangozu) - Anlatım Kartı

**Problem:** Deniz salyangozlarının cinsiyeti, boyutları ve ağırlıklarından halka sayısını, yani yaşını tahmin etmek (mikroskopla halka saymak yerine). Regresyon problemi. Yarışma metriği: RMSLE.

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** 90.615 salyangoz, eksik veri yok; halka sayısı 1-29, ortalama 9,7.
2. **Grafiklerle inceledik:** Yavruların halka sayısı düşük; tüm ölçümler yaşla ilişkili, en güçlüsü kabuk ağırlığı (0,69). İlişki düz bir çizgi değil.
3. **Veriyi hazırladık:** Cinsiyeti `get_dummies` ile sayıya çevirdik.
4. **Hocanın 3. gün regresyon `algo_test`'i (22 model) ile denemeler yaptık:** Veri büyük olduğu için karşılaştırmayı derste kullandığımız `sample` ile 10.000'lik örnekte yaptık.
   - Tüm sütunlar: MLP en iyi (R² ~0,65), Gradient Boosting ve CatBoost çok yakın
   - Kabuk oranı eklenince: değişiklik yok
   - Cinsiyet çıkarılınca: fark binde birler düzeyinde
5. **Model seçtik:** Tüm sütunlarla MLP, `algo_test`'teki ayarla ve MinMaxScaler ile; tüm veriyle eğitildi (R² 0,64, RMSE 1,9 halka).
6. **Sonucu inceledik:** Genç salyangozlar iyi tahmin ediliyor; yaşlılarda tahmin düşük kalıyor.
7. **Modeli ve ölçekleyiciyi kaydettik, Kaggle dosyasını hazırladık.**

**Neden bu model:** Hocanın regresyon `algo_test`'inde tüm sütunlarla en yüksek R²'yi MLP verdi.

**Önemli dersler:**
- Büyük veride modelleri karşılaştırmak için örneklem yeterli; son model tüm veriyle kurulur.
- İlişki doğrusal değilse eğri çizebilen modeller (MLP, ağaç modelleri) doğrusal regresyonu geçer.
- MLP gibi modellerin skoru çalıştırmadan çalıştırmaya biraz değişir.
