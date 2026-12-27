# Calorie Expenditure - Anlatım Kartı

**Problem:** Bir antrenmanda yakılan kaloriyi tahmin etmek. Elimizde cinsiyet, yaş, boy, kilo, antrenman süresi, nabız ve vücut ısısı var. 750.000 antrenmanla öğrenip 250.000 antrenmanı tahmin ediyoruz. Regresyon problemi; yarışma metriği RMSLE. Kaggle Playground S5E5.

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** Eksik veri yok. Kalori 1-314 arasında, ortalama 88.
2. **Korelasyon ve grafiklerle inceledik:** Kaloriyi en çok süre (0,96), nabız (0,91) ve vücut ısısı (0,83) belirliyor. Süre ile kalori arasında yukarı kıvrılan bir eğri var; aynı sürede nabzı yüksek olan daha çok yakıyor.
3. **Veriyi hazırladık:** Cinsiyeti `get_dummies` ile 0/1 yaptık.
4. **Hocanın 3. gün regresyon `algo_test`'i (22 model) ile denemeler yaptık:** Veri çok büyük olduğu için karşılaştırmayı `sample` ile 10.000'lik örnekte yaptık.
   - A. Tüm sütunlar: CatBoost 0,996 (doğrusal regresyon 0,969)
   - B. Süre × nabız çarpımı eklenince: CatBoost değişmedi, doğrusal regresyon 0,983'e çıktı
   - C. Altın kural (yalnızca vücut ısısı): 0,82; süre ve nabız 0,90'ın üstünde kaldığı için dışarıda kaldı
   - D. Kural + süre ve nabız: 0,967
5. **Model seçtik:** Tüm sütunlarla CatBoost, tüm veriyle eğitildi (R² 0,997, RMSE 3,56 kalori).
6. **Değişken önemine baktık:** Süre %63, nabız %19, yaş %11.
7. **Modeli kaydettik, Kaggle dosyasını hazırladık:** Negatif çıkan tahminleri `np.where` ile 0'a çektik; tahminler 0-308, ortalama 88,2.

**Neden bu model:** Hocanın regresyon `algo_test`'inde dört denemenin üçünde açık ara birinci oldu ve her çalıştırmada aynı sonucu veriyor.

**Önemli dersler:**
- Ağaç modelleri sütunlar arasındaki birlikte etkiyi kendileri bulur; çarpım sütunu ancak doğrusal modele yardım eder.
- Altın kural, hedefle 0,90'ın üstünde ilişkili güçlü sütunları dışarıda bırakabilir; sonucu her zaman denemeyle kontrol etmek gerekir.
- Kalori gibi negatif olamayacak bir değeri tahmin ederken negatif tahminleri 0'a çekmek gerekir.
