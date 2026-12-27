# Obezite Riski - Anlatım Kartı

**Problem:** Kişilerin yaşı, boyu, kilosu, yeme alışkanlıkları ve günlük hareketlerinden yedi kilo seviyesinden hangisinde olduğunu tahmin etmek (Zayıf, Normal, Fazla Kilolu I-II, Obez I-II-III). Yedi sınıflı sınıflandırma problemi. Metrik: doğruluk (accuracy).

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** 20.758 kişi, eksik veri yok, yedi seviye dengeli.
2. **Grafiklerle inceledik:** Derste yazdığımız BMI formülüyle seviyelerin BMI'a göre kusursuz sıralandığını gördük. Obez II neredeyse yalnızca erkeklerde, Obez III neredeyse yalnızca kadınlarda. Ailede fazla kilo öyküsü olmayanlar üst seviyelerde neredeyse hiç yok.
3. **Veriyi hazırladık:** Test verisinde eğitimde olmayan bir değer bulunduğu için iki veriyi `pd.concat` ile birleştirdik. Seviyeleri `map` ile sayıya, metin sütunlarını `get_dummies` ile 0/1 sütunlarına çevirdik. Ardından derste öğrendiğimiz hedefi dolu ve boş satırlar yöntemiyle (`full`/`empty`) veriyi yeniden ayırdık.
4. **Korelasyona baktık:** Kilonun korelasyonu 0,92 ile altın kuralın üst sınırını (0,90) aşıyor.
5. **Hocanın `algo_test`'i ile denemeler yaptık:**
   - Tüm sütunlar, ölçeksiz: Gradient Boosting 0,904
   - MinMaxScaler ile ölçekli: Gradient Boosting yine 0,904; Logistic Regression 0,705'ten 0,820'ye çıktı
   - BMI eklenince: basit modeller iyileşti, Gradient Boosting değişmedi
   - Altın kurala körü körüne uyulunca kilo çıktı: skor 0,696'ya düştü
   - Altın kural + kilo (alan bilgisiyle istisna): 0,849
6. **Model seçtik:** Tüm sütunlarla, ölçeksiz Gradient Boosting (0,90).
7. **Sonucu inceledik:** Obez II ve III neredeyse hatasız; en zor olanlar komşu seviyeler Fazla Kilolu I ve II. Model en çok kiloya, sonra sebze tüketimine, cinsiyete ve boya bakıyor (`feature_importances_`).
8. **Modeli kaydettik, Kaggle dosyasını hazırladık.**

**Neden bu model:** Hocanın `algo_test`'inde en yüksek F1'i Gradient Boosting verdi; ölçeklemeden de etkilenmiyor.

**Önemli dersler:**
- Altın kural bir başlangıç noktasıdır; alan bilgisi (obezite = kilo) gerektiğinde onu esnetir.
- Ölçekleme Logistic Regression gibi modellere çok şey kazandırır, ağaç modellerini etkilemez.
