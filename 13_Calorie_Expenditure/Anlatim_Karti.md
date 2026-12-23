# Calorie Expenditure - Anlatım Kartı

**Problem:** Bir antrenmanda yakılan kaloriyi tahmin etmek. Elimizdeki bilgiler cinsiyet, yaş, boy, kilo, süre, nabız ve vücut ısısı. 750.000 antrenmanla öğrenip 250.000 antrenmanı tahmin ediyoruz. Metrik: RMSLE. Kaggle Playground S5E5, 4.318 takım.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Eksik veri yok. Yakılan kalori 1 ile 314 arasında.
2. **Grafiklerle hikâyeyi bulduk:** Kaloriyi en çok süre (0,96), nabız (0,91) ve vücut ısısı (0,83) belirliyor. 5 dakikaya kadar süren antrenmanlarda ortalama 12 kalori, 25-30 dakikalıklarda 188 kalori yakılıyor. Aynı sürede nabzı yüksek olan daha çok yakıyor.
3. **Doğrusal modeli denedik:** Hata 11,13 kalori ve 21.082 negatif tahmin çıktı. Kısa antrenmanlarda düz çizgi sıfırın altına iniyor.
4. **Süre × nabız çarpımını ekledik:** Doğrusal modelin hatası 8,01'e indi. XGBoost'ta ise neredeyse fark yok (3,82'den 3,80'e), çünkü ağaç modeli bu etkiyi kendisi buluyor.
5. **Modelleri karşılaştırdık (algo_test, 100.000 satırlık örneklemde):** CatBoost 3,54 ile açık ara birinci oldu, XGBoost 3,93.
6. **Final model:** Tüm veriyle CatBoost. Tüm veride hata 3,58, testte hiç negatif tahmin yok. Modelin en çok baktığı bilgiler süre (%63), nabız (%19) ve yaş (%11). Model joblib ile kaydedildi.
7. **Kaggle'a gönderdik:** Özel tablo 0,06124, açık tablo 0,05931 RMSLE. Birincinin skoru 0,05841. Dosya sıkıştırılmış Parquet olarak gönderildi.

**Neden bu model:** CatBoost en düşük hatayı verdi ve negatif tahmin üretmedi. Negatif tahmin yok önemli, çünkü RMSLE onları çok ağır cezalandırıyor.

**Önemli ders:** Bir etkileşim sütunu (süre × nabız) doğrusal model için büyük fark yaratır, ağaç modelleri içinse gereksizdir. Yarışmanın ölçüsü model seçimini etkiler.

**Geliştirme fikri (hocaya danışılacak):** Hedefin logaritmasıyla eğitmek (np.log1p) RMSLE'yi doğrudan hedefler ve genelde skoru belirgin şekilde iyileştirir. Bu, hocanın kodlarında olmayan bir ek.
