# Kannada MNIST (CNN) - Anlatım Kartı

**Problem:** Hindistan'ın Kannada dilinde yazılmış 0-9 rakamlarının 28×28 gri resimlerini tanımak. 60.000 eğitim, 5.000 test resmi; ayrıca farklı kişilerin yazdığı 10.240 resimlik Dig-MNIST kontrol seti. Görüntü sınıflandırma; metrik accuracy.

**Adım adım ne yaptık (yalnızca 5. gün CNN dersi ve 12. gün CNN modelleriyle):**
1. **Veriyi tanıdık:** Her rakamdan 6.000 resim, sınıflar dengeli. `imshow` ile resimlere baktık; Dig-MNIST yazıları daha kalın.
2. **Hazırladık:** 784 pikseli 28×28 resme çevirdik, 255'e bölerek normalize ettik, %20'yi kontrol için ayırdık.
3. **Hocanın üç CNN yapısını denedik (10 epoch):**
   - A. 5. gün MNIST modeli (tek Conv2D): kontrol 0,989, Dig-MNIST 0,70
   - B. 12. gün deri kanseri CNN'i (Conv2D 32-64, Dense 128): kontrol 0,992-0,995, Dig-MNIST 0,75-0,78
   - C. 12. gün sokak lezzetleri CNN'i (BatchNormalization + Dropout + l2): kontrol 0,989-0,990, Dig-MNIST 0,78-0,79
4. **Final model:** B. Kaggle testi eğitimle aynı kaynaktan geldiği için kontrol doğruluğuna göre seçtik; B üç çalıştırmanın üçünde de kontrolde birinci oldu.
5. **Dig-MNIST'te confusion matrix ve classification report:** En çok 0-9, 3-5, 7-6 ve 8-6 karışıyor.
6. **Modeli .h5 olarak kaydettik, Kaggle dosyasını hazırladık.** Kaggle'da internet kapalı çalıştırılan defter özel tabloda 0,97300, genel tabloda 0,97220 aldı.

**Neden bu model:** Hocanın CNN yapıları arasında Kaggle testini en iyi temsil eden kontrol kısmında her çalıştırmada en yüksek doğruluğu verdi.

**Önemli dersler:**
- Model eğitimdeki yazı biçimine alışıyor; farklı kişilerin el yazısında başarı 0,99'dan 0,75 civarına düşüyor.
- Dropout ve BatchNormalization ezberi azaltıp farklı el yazısında genellemeyi biraz iyileştiriyor.
- Derin öğrenmede ağırlıklar rastgele başladığı için sonuçlar çalıştırmadan çalıştırmaya değişiyor.
