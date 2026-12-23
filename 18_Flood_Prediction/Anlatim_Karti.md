# Flood Prediction - Anlatım Kartı

**Problem:** Bir bölgenin sel olasılığını, 0-16 arası puanlanmış 20 risk faktöründen tahmin etmek. Bu faktörler arasında muson şiddeti, baraj kalitesi, ormansızlaşma ve kötü planlama gibi etkenler var. 1,1 milyon bölgeyle öğrenip 745.305 bölgeyi tahmin ediyoruz. Metrik: R². Kaggle Playground S4E5, 2.794 takım.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Eksik veri yok. Sel olasılığı dar bir aralıkta (0,29-0,73).
2. **İlişki tablosunda ipucunu bulduk:** 20 faktörün hepsi sel olasılığıyla neredeyse aynı güçte ilişkili (0,18-0,19). Hiçbiri öne çıkmıyordu.
3. **Toplamı denedik:** 20 puanın toplamını alınca sel olasılığıyla ilişki 0,919'a çıktı. Grafikte neredeyse düz bir çizgi oluşuyor.
4. **Modelleri sınadık:** Doğrusal regresyon (0,8445) XGBoost'u (0,8107) geçti, çünkü toplamı kendisi kuruyor. Toplam sütununu ekleyince XGBoost 0,8668'e çıktı.
5. **Modelleri karşılaştırdık (algo_test, 100.000 satırlık örneklemde):** GradientBoosting 0,8670, CatBoost 0,8667. Tüm ağaç modelleri doğrusal modeli geçti.
6. **Final model:** Tüm veriyle CatBoost. GradientBoosting ile fark yok denecek kadar küçük, ama CatBoost büyük veride çok daha hızlı eğitiliyor. Kararın %97'si toplam sütununa dayanıyor. Model joblib ile kaydedildi.
7. **Kaggle'a gönderdik:** Özel tablo 0,86709, açık tablo 0,86735. Birincinin skoru 0,86905. Dosya 20 MB olduğu için sıkıştırılmış Parquet olarak gönderildi.

**Neden bu model:** Toplam sütunuyla birlikte en yüksek R²'yi veren modellerden biri ve 1,1 milyon satırda hızlı.

**Önemli ders:** Hiçbir sütun öne çıkmıyorsa, sütunlar birlikte bir şey anlatıyor olabilir. Basit bir toplam sütunu, model değiştirmekten çok daha büyük bir kazanç sağladı.
