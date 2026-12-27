# At Sağlığı - Anlatım Kartı

**Problem:** Kolik tedavisi gören atların muayene bulgularından (ateş, nabız, ağrı, karın muayenesi, kan değerleri) atın yaşayacağını, öleceğini ya da uyutulacağını tahmin etmek. Üç sınıflı sınıflandırma problemi. Metrik: micro F1 (accuracy).

**Adım adım ne yaptık (yalnızca dersteki kodlarla):**
1. **Veriyi tanıdık:** 1.235 at; eksikler yalnızca metin sütunlarında. %46 yaşamış, %33 ölmüş, %20 uyutulmuş.
2. **Grafiklerle inceledik:** Ağrısız atların %95'i, aşırı ağrısı olanların %18'i yaşamış. Yavruların %72'si ölmüş. Kanlı karın sıvısı ve soğuk bacaklar kötü işaret. Ölen atlarda nabız ve kan hücresi hacmi yüksek.
3. **Veriyi hazırladık:** Test verisinde eğitimde olmayan bir değer bulunduğu için iki veriyi `pd.concat` ile birleştirdik. Eksikleri, derste `fillna('pending')` örneğinde yaptığımız gibi ayrı bir değerle doldurduk. Sonucu `map` ile, metin sütunlarını `get_dummies` ile sayıya çevirdik. Ardından derste öğrendiğimiz `full`/`empty` yöntemiyle veriyi yeniden ayırdık.
4. **Korelasyona baktık:** En ilişkili bulgu nabız (0,33); 12 sütun 0,20'nin üstünde.
5. **Hocanın `algo_test`'i ile denemeler yaptık:**
   - Tüm sütunlar, ölçeksiz: Gradient Boosting ve Random Forest 0,70–0,72
   - MinMaxScaler ile ölçekli: Logistic Regression ve MultinomialNB iyileşti
   - Hastane numarası çıkarılınca: Gradient Boosting 0,73 ile kararlı en iyi sonuç
   - Altın kuralla 12 sütun: 0,61'e düştü
6. **Model seçtik:** Hastane numarası çıkarılmış veriyle Gradient Boosting (0,72–0,73). Random Forest'ın tek seferlik yüksek skorları çalıştırmadan çalıştırmaya değiştiği için kararlı sonuca göre seçtik.
7. **Sonucu inceledik:** Yaşayan atlar en iyi tahmin ediliyor; ölen ve uyutulan atlar birbirine karışıyor. Model en çok nabız, protein ve mide sıvısının pH'ına bakıyor (`feature_importances_`).
8. **Modeli kaydettik, Kaggle dosyasını hazırladık.**

**Neden bu model:** Hocanın `algo_test`'inde kararlı olarak en yüksek F1'i Gradient Boosting verdi.

**Önemli dersler:**
- Kayıt numarası gibi bulgu olmayan sütunlar modeli yanıltabilir; çıkarmak sonucu iyileştirebilir.
- Küçük veride skorlar çalıştırmadan çalıştırmaya oynar; tek bir yüksek sonuca güvenmemek gerekir.
