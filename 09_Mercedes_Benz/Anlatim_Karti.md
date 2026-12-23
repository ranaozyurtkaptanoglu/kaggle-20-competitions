# Mercedes-Benz Greener Manufacturing - Anlatım Kartı

**Problem:** Mercedes-Benz araçlarının test bankosunda geçirdiği süreyi (saniye), 8 kategorik ve 368 adet 0/1 donanım sütunundan tahmin etmek. Sütunların anlamları gizli. 4.209 araçla öğrenip 4.209 aracı tahmin ediyoruz. Metrik: R².

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Sütun sayısı satır sayısına göre çok fazla. Ortalama test süresi 101 saniye, ama 265 saniyelik bir uç değer var; 150 saniyeyi aşan 15 araç.
2. **Sabit sütunları bulduk:** 12 sütun her araçta aynı değeri taşıyor; attık.
3. **Grafiklerle ipuçlarını bulduk:** X0 değerine göre ortalama süre 76'dan 152 saniyeye kadar değişiyor; X0 büyük olasılıkla aracın temel tipi. Donanım sütunlarından X314 ve X261 süreyle güçlü ilişkili.
4. **Kategorikleri sayıya çevirmeyi denedik:** get_dummies 0,521, LabelEncoder 0,5423. Az veride çok sütun modelin dağılmasına yol açıyor; LabelEncoder seçildi.
5. **Uç değerleri eğitimden çıkardık:** R² 0,5494'e çıktı (yalnızca eğitimden çıkarıldı, ölçüm kısmına dokunulmadı).
6. **Tek sütunun gücünü gördük:** Yalnızca X0 ile R² 0,5437; tüm sütunlarla 0,5494.
7. **Modelleri karşılaştırdık (algo_test):** GradientBoosting 0,5494, CatBoost 0,5334, Ridge 0,5187; DecisionTree 0,17.
8. **Final model:** Uç değerler çıkarılmış veriyle GradientBoosting; en önemli sütunlar X314 (%60) ve X315. joblib ile kaydedildi.
9. **Kaggle'a gönderdik:** Private 0,54563, public 0,54798. Zirve yaklaşık 0,555.

**Neden bu model:** Kendi 5 bölmeli ölçümümüzde açık ara en iyisiydi ve Kaggle skoru beklentiyle örtüştü.

**Önemli ders:** Az sayıda uç değer bütün modeli bozabilir; onları eğitimden çıkarmak işe yarar. Çok sütunlu verilerde bilginin büyük kısmı bazen tek bir sütunda toplanmıştır.
