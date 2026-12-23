# Bike Sharing Demand - Anlatım Kartı

**Problem:** Washington D.C.'deki Capital Bikeshare sisteminin 2011-2012 kayıtlarından (tarih-saat, mevsim, tatil, iş günü, hava, sıcaklık, nem, rüzgâr) her saat kiralanacak bisiklet sayısını tahmin etmek. Eğitim her ayın 1-19. günleri (10.886 saat), test 20. günden ay sonuna (6.493 saat). Metrik: RMSLE.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Eksik veri yok. Eğitimdeki casual ve registered sütunlarının toplamı hedefin kendisi ve testte yoklar; modele verseydik veri sızıntısı olurdu, sildik.
2. **Tarihten bilgi çıkardık:** pd.to_datetime ile saat, ay, yıl ve haftanın gününü çıkardık. Ayın günü bilgisini kullanmadık, çünkü testteki günler eğitimde hiç yok.
3. **Grafiklerle hikâyeyi bulduk:** İş günlerinde sabah 8 (480) ve akşam 17'de (529) zirve var: işe gidip gelenler. Tatillerde zirve öğlene kayıyor. 2012'de kullanım bir yılda %65 artmış. Yağmurlu havada kiralama yarıya iniyor.
4. **Tarih bilgisini denedik:** RandomForest'ın hatası (RMSE) 153'ten 42,5'e düştü.
5. **Negatif tahminleri yakaladık:** XGBoost ve CatBoost RMSE'de biraz daha iyi ama yüzlerce negatif bisiklet sayısı tahmin ediyor. RMSLE bunu çok ağır cezalandırıyor. RandomForest ve ExtraTrees hiç negatif tahmin vermiyor.
6. **Zamana göre kontrol yaptık:** Ayın 1-14. günleriyle eğitip 15-19'u tahmin ettik (testin yapısına benzer); RandomForest 49,69, ExtraTrees 49,75.
7. **Final model:** RandomForest; en önemli bilgi saat (%61), ardından yıl ve sıcaklık. joblib ile kaydedildi.
8. **Kaggle'a gönderdik:** RMSLE 0,47043.

**Neden bu model:** Negatif tahmin üretmeyen ve zaman sıralı kontrolde en iyi olan model RandomForest'tı.

**Önemli ders:** Bir modelin hatası düşük görünse bile ürettiği tahminler mantıklı mı diye bakmak gerekir (negatif bisiklet sayısı olmaz). Test gelecekteki günlerden oluşuyorsa, kendi ölçümü de zamana göre ayırarak yapmak daha gerçekçi sonuç verir.

**Geliştirme fikri (hocaya danışılacak):** Hedefin logaritmasıyla eğitmek RMSLE'yi genelde belirgin şekilde iyileştirir; bu, hocanın kodlarında olmayan bir ek gerektiriyor.
