# Bisiklet Kiralama - Anlatım Kartı

**Problem:** Washington D.C.'deki bisiklet paylaşım sisteminin saatlik kayıtlarından (tarih-saat, mevsim, tatil, hava, sıcaklık, nem, rüzgâr) her saat kaç bisiklet kiralanacağını tahmin etmek. Regresyon problemi. Yarışma metriği: RMSLE.

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** 10.886 saat, eksik veri yok. Testte olmayan `casual` ve `registered` sütunlarını çıkardık.
2. **Tarihten bilgi çıkardık:** `pd.to_datetime` ile saati, ayı, yılı ve gün adını (`dt.hour`, `dt.month`, `dt.year`, `dt.day_name()`) ayrı sütunlara aldık. Eğitimde ayın 1-19, testte 20-31. günleri olduğu için ayın gününü kullanmadık.
3. **Grafiklerle inceledik:** İş günlerinde sabah 8 ve akşam 17'de iki zirve (işe gidiş-dönüş), tatillerde öğleden sonra tek zirve var. 2012'de kiralama %65 artmış; kötü havada düşüyor.
4. **Hocanın 3. gün regresyon `algo_test`'i (22 model) ile denemeler yaptık:**
   - Tarih bilgisi olmadan: R² 0,37
   - Saat, ay, yıl ve günün adı eklenince: R² 0,96 (CatBoost)
   - Korelasyon altın kuralıyla 5 sütun: R² 0,76 (iş günü çıkınca zirveler kayboldu)
5. **Model seçtik:** Tarih bilgileriyle CatBoost (R² 0,956, RMSE 38 bisiklet).
6. **Sonucu inceledik:** Model en çok saate, sonra iş gününe ve yıla bakıyor (`feature_importances_`). 70 negatif tahmin vardı; Kaggle dosyasında `np.where` ile 0 yaptık.
7. **Modeli kaydettik, Kaggle dosyasını hazırladık.**

**Neden bu model:** Hocanın regresyon `algo_test`'inde en yüksek R²'yi CatBoost verdi.

**Önemli dersler:**
- Zaman verisinde en değerli bilgi çoğu zaman tarihin içinde saklıdır (saat, gün, yıl).
- Korelasyonu düşük bir sütun (iş günü), başka bir sütunla (saat) birlikte çok önemli olabilir.
