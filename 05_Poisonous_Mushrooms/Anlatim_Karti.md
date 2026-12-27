# Zehirli Mantarlar - Anlatım Kartı

**Problem:** 3 milyondan fazla mantarın şapka, sap, solungaç, halka ve renk özelliklerinden zehirli (p) mi yenilebilir (e) mi olduğunu tahmin etmek. İki sınıflı sınıflandırma problemi. Metrik: Matthews korelasyon katsayısı (MCC).

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** 3,1 milyon mantar, hedef dengeli (%55 zehirli). Bazı sütunların %90'ı boş; yapay veri olduğu için anlamsız harfler de var.
2. **Grafiklerle inceledik:** Halka tipi 'z' olanların %99,6'sı zehirli. İlkbahar ve kış mantarları çoğunlukla yenilebilir. Zehirli mantarlar daha küçük ve ince. Spor izi renginin boş olması bile bir ipucu.
3. **Veriyi hazırladık:** Veri çok büyük olduğu için derste kullandığımız `sample` ile 200.000 mantarlık örnek aldık ve büyük tabloyu `del` ile sildik. Metin sütunlarındaki eksikleri, derste `fillna('pending')` örneğinde yaptığımız gibi ayrı bir değerle doldurduk ve `LabelEncoder` ile sayıya çevirdik. Örnek ile testi `pd.concat` ile birleştirip derste öğrendiğimiz `full`/`empty` yöntemiyle yeniden ayırdık.
4. **Korelasyona baktık:** Hiçbir sütun 0,20'ye ulaşmadığı için altın kural bu veride uygulanamadı.
5. **Hocanın `algo_test`'i ile denemeler yaptık:**
   - Tüm sütunlar, ölçeksiz: Random Forest 0,991
   - MinMaxScaler ile ölçekli: değişiklik yok (ağaç modeli)
   - Çoğu boş dört sütun çıkarılınca: fark binde birin altında
6. **Model seçtik:** Tüm sütunlarla, ölçeksiz Random Forest (0,99).
7. **Sonucu inceledik:** Zehirli ve yenilebilirleri eşit başarıyla ayırıyor. Önem pek çok sütuna dağılmış; en önemlisi sap kalınlığı (`feature_importances_`).
8. **Modeli kaydettik, Kaggle dosyasını hazırladık.**

**Neden bu model:** Hocanın `algo_test`'inde her denemede en yüksek F1'i Random Forest verdi. Harflerden gelen sayıların büyüklük anlamı olmadığı için ağaç modelleri doğrusal modellerden çok daha başarılı.

**Önemli dersler:**
- Çok büyük veride modelleri karşılaştırmak için örneklem yeterli olabilir.
- Eksik olmak da bir bilgidir; ayrı bir değerle doldurmak bu bilgiyi korur.

**Not:** Random Forest modeli yaklaşık 65 MB; GitHub'a tarayıcıdan yüklenebilecek boyutun (25 MB) üstünde.
