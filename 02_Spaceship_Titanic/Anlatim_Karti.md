# Spaceship Titanic - Anlatım Kartı

**Problem:** 2912 yılında Spaceship Titanic bir uzay-zaman anomalisine çarpıyor, yolcuların yarısı başka bir boyuta ışınlanıyor. 8.693 yolcunun kaydından öğrenip 4.277 yolcunun ışınlanıp ışınlanmadığını tahmin etmek. İki sınıflı sınıflandırma problemi. Metrik: doğruluk (accuracy).

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** Her sütunda yaklaşık %2 eksik veri var; hedef dengeli (%50,4 ışınlanmış).
2. **Grafiklerle inceledik:** Kriyo-uykudakilerin %81,8'i ışınlanmış (uyanıklarda %32,9). Europa'dan gelenler ve çocuklar daha sık ışınlanmış. Hiç harcama yapmayanların çoğu ışınlanmış, çünkü uyuyan yolcu harcama yapamıyor.
3. **Veriyi hazırladık:** Eğitim ve test verisini `pd.concat` ile birleştirdik. Eksikleri mod, medyan ve 0 ile doldurduk. `PassengerId`, `Name` ve `Cabin` sütunlarını çıkardık (derste metin bölme görmediğimiz için Cabin'i ayrıştırmadık). True/False sütunlarını sayıya, gezegen ve varış noktasını `get_dummies` ile 0/1 sütunlarına çevirdik. Ardından derste öğrendiğimiz hedefi dolu ve boş satırlar yöntemiyle (`full`/`empty`) veriyi yeniden ayırdık.
4. **Korelasyona baktık:** Hedefle en ilişkili sütun kriyo-uyku (0,46).
5. **Hocanın `algo_test`'i ile denemeler yaptık:**
   - Tüm sütunlar, ölçeksiz: Gradient Boosting 0,784
   - MinMaxScaler ile ölçekli: Gradient Boosting 0,784 (ağaç modelleri ölçeklemeden etkilenmiyor)
   - Toplam harcama sütunu eklenince: iyileşme yok
   - Korelasyon altın kuralıyla 4 sütun: skor düştü (0,766)
   - VIP çıkarılınca: değişiklik yok
6. **Model seçtik:** Tüm sütunlarla, ölçeksiz Gradient Boosting (0,78).
7. **Sonucu inceledik:** Işınlananları iyi yakalıyor (recall 0,85). Model en çok kriyo-uykuya, ardından spa, sanal gerçeklik ve oda servisi harcamalarına bakıyor (`feature_importances_`).
8. **Modeli kaydettik, Kaggle dosyasını hazırladık:** Tahminler True/False biçimine çevrildi.

**Neden bu model:** Hocanın `algo_test`'inde her denemede en yüksek F1'i Gradient Boosting verdi.

**Önemli dersler:**
- Hedefle korelasyonu düşük sütunlar tek başlarına zayıf görünse de birlikte modele bilgi katabilir.
- Ağaç tabanlı modeller ölçeklemeden etkilenmez.
