# TPS Jul 2022 (Kümeleme) - Anlatım Kartı

**Problem:** Hedef sütunu olmayan 98.000 satır ve 29 sayısal sütunluk veride satırları benzerliklerine göre gruplara ayırmak. Kümeleme problemi; yarışma metriği Adjusted Rand Index (ARI). Kaggle Tabular Playground Series, Temmuz 2022.

**Adım adım ne yaptık (yalnızca 4. gün kümeleme dersindeki kodlarla):**
1. **Veriyi tanıdık:** Eksik veri yok; sütunlar üç gruba ayrılıyor.
2. **Korelasyonla gürültüyü bulduk:** 15 sütunun (f_00-f_06, f_14-f_21) hiçbir sütunla ilişkisi 0,01'i geçmiyor; grup yapısı kalan 14 sütunda.
3. **Veriyi hazırladık:** Uzaklık hesabı için StandardScaler ile ölçekledik. Silhouette büyük veride yavaş olduğu için karşılaştırmaları `sample` ile 10.000 satırda yaptık.
4. **Hocanın kümeleme yöntemleriyle denemeler yaptık:**
   - A. Tüm 29 sütunla elbow döngüsü (KMeans + silhouette): silhouette 0,03-0,04
   - B. Seçili 14 sütunla: silhouette yaklaşık iki katı (0,08); KElbowVisualizer dirseği 5'te işaretledi ama belirgin bir kırılma yok
   - C. Dendrogram ve AgglomerativeClustering: silhouette 0,031, KMeans'in altında
   - D. DBSCAN: bütün noktaları gürültü (-1) saydı, hiç küme bulamadı
5. **Kaggle'ın geri bildirimiyle küme sayısını seçtik:** Önceki gönderimlerde en iyi ARI seçili 14 sütun ve 6 kümeyle geldi (özel tablo 0,26117).
6. **Final model:** Seçili 14 sütunla, tüm veride KMeans(6); model ve ölçekleyici kaydedildi.

**Neden bu model:** Hocanın kümeleme yöntemleri arasında bu veride en iyi ayrımı KMeans verdi; küme sayısını Kaggle'ın ARI geri bildirimi belirledi.

**Önemli dersler:**
- Etiketsiz veride de korelasyon tablosu gürültü sütunlarını gösterebilir.
- Silhouette ve dirsek yöntemi küme sayısını her zaman net göstermez.
- KMeans grupları yuvarlak ve benzer büyüklükte varsayar; gruplar farklı biçimdeyse sınırlı kalır (birincinin ARI'si 0,83).
