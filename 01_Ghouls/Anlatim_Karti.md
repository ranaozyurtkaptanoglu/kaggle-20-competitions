# Ghouls, Goblins ve Ghosts - Anlatım Kartı

**Problem:** Kaggle'ın Cadılar Bayramı yarışması. 371 yaratığın ölçümlerinden türünü (Ghoul, Goblin, Ghost) öğrenip 529 yaratığın türünü tahmin etmek. Üç sınıflı bir sınıflandırma problemi. Metrik: doğruluk (accuracy).

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** 371 satır, 4 ölçüm (kemik, çürümüş et, saç, ruh) ve renk. Eksik veri yok, üç tür neredeyse eşit dağılmış.
2. **Grafiklerle türleri karşılaştırdık:** Ghost'lar belirgin biçimde ayrılıyor; Ghoul ve Goblin iç içe. Renk türleri ayırt etmiyor gibi görünüyordu.
3. **Metni sayıya çevirdik:** Tür adlarını sözlük ve `map` ile, rengi `get_dummies` ile sayıya çevirdik.
4. **Korelasyona baktık:** Tür ile en ilişkili sütun çürümüş et oranı (0,42). Dört ölçüm de altın kurala (0,20–0,90) uyuyor.
5. **Hocanın `algo_test`'i ile denemeler yaptık:** Her denemede sadece modele verilen sütunları değiştirdik.
   - Renkli, ölçeksiz: en iyi AdaBoost (0,71)
   - Renkli, MinMaxScaler ile: ölçekleme çok az etki etti
   - Renksiz, MinMaxScaler ile: Logistic Regression 0,72'ye çıktı. Renk gürültüydü, çıkardık.
   - Sütun çarpımlarıyla yeni sütunlar: AdaBoost 0,75 ile en iyi sonuç
   - Çürümüş et çıkarılınca: modellerin çoğu zayıfladı
6. **Model seçtik:** En iyi kurgu çarpım sütunlu olan, en iyi model AdaBoost (0,75). Random Forest'ın skoru her çalıştırmada değiştiği için seçimi her seferinde aynı çıkan sonuca göre yaptık.
7. **Hataları inceledik:** Karışıklık matrisinde en çok karışan tür Goblin (f1 0,65).
8. **Modeli kaydettik:** AdaBoost modeli ve MinMaxScaler ölçekleyicisi, `joblib` ile.
9. **Kaggle dosyasını hazırladık:** Test verisine aynı hazırlığı uyguladık. Tahminler: 217 Ghoul, 169 Ghost, 143 Goblin.

**Neden bu model:** Hocanın `algo_test`'inde en yüksek F1'i, sütunlarla üretilen yeni özelliklerle AdaBoost verdi.

**Önemli dersler:**
- Bilgi taşımayan bir sütun (renk) modele gürültü katar.
- Hedefle en ilişkili sütunu (çürümüş et) çıkarmak modeli zayıflatır.
- Hocanın `algo_test`'indeki MultinomialNB negatif değer kabul etmediği için ölçeklemede MinMaxScaler kullanılır.
