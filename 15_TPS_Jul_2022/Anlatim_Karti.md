# Tabular Playground Series Jul 2022 (Kümeleme) - Anlatım Kartı

**Problem:** Etiketi olmayan 98.000 satırlık veriyi, 29 sayısal sütuna bakarak benzer gruplara (kümelere) ayırmak. Kaggle bulduğumuz grupları gerçek gruplarla Adjusted Rand Index (ARI) ile karşılaştırıyor: 1 birebir aynı, 0 rastgele. 1.254 takım yarıştı.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Eksik veri yok. Sütunlar üç farklı tipte: standart normal ondalıklılar, 0-44 arası tam sayılar ve daha geniş dağılımlı ondalıklılar.
2. **İlişki tablosuyla gürültüyü ayıkladık:** 15 sütun hiçbir sütunla ilişkili değil (en fazla 0,01). Bunlar gürültü. Kalan 14 sütun (f_07-f_13, f_22-f_28) birbirleriyle ilişkili; grup yapısı bunlarda saklı.
3. **Ölçekledik:** KMeans uzaklık hesapladığı için StandardScaler kullandık.
4. **Küme sayısını aradık:** Dirsek yönteminde net bir kırılma yok. Silhouette çok düşük (0,07-0,08) çıktı, çünkü gruplar iç içe geçmiş. Gürültüyü çıkarmak silhouette'i ikiye katladı.
5. **Kaggle'ın geri bildirimiyle denedik:** Etiket olmadığı için seçimleri kendi verimizde ölçemedik. Bu yüzden beş farklı dosya gönderdik. Gürültüyü çıkarmak skoru çok az artırdı (0,2419'dan 0,2421'e). En iyi küme sayısı 6 çıktı (0,26117).
6. **Final model:** Seçili 14 sütunla, 6 kümeli KMeans. Model ve ölçekleyici joblib ile kaydedildi.
7. **Sonuç:** Özel tablo 0,26117, açık tablo 0,25747 ARI. Birincinin skoru 0,83130.

**Neden bu model:** Hocamızın kümeleme dersindeki araçlar arasında bu büyüklükte veriye uygulanabilen yöntem KMeans. Hiyerarşik kümeleme 98.000 satırda bellek açısından çok ağır.

**Önemli ders:** Bir algoritmanın varsayımları veriye uymuyorsa ayar yapmak sınırlı fayda sağlar. KMeans yuvarlak ve eşit büyüklükte gruplar arar; bu verideki gruplar ise farklı şekilli ve iç içe. Etiketsiz veride de ilişki tablosu hangi sütunların bilgi taşıdığını gösterebilir.

**Geliştirme fikri (hocaya danışılacak):** En iyi takımlar Gaussian Mixture (BayesianGaussianMixture) kullandı. Bu model her kümenin kendi şeklini öğrenebiliyor ve ARI'yi 0,6'nın üzerine çıkarabilir. Ancak hocanın kodlarında yok.
