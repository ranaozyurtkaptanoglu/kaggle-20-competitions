# Kannada MNIST - Anlatım Kartı

**Problem:** Hindistan'ın Kannada alfabesiyle el yazısıyla yazılmış 0-9 rakamlarını 28×28 gri resimlerden tanımak. 60.000 resimle öğrenip gizli test setini tahmin ediyoruz. Metrik: doğruluk. 1.213 takım. Bu bir kod yarışması: gönderim, internet kapalı bir Kaggle notebook'unun yeniden çalıştırılmasıyla yapılıyor.

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** Her rakamdan tam 6.000 resim var, sınıflar dengeli. Ayrıca farklı kişilerin yazdığı 10.240 resimlik Dig-MNIST adlı ek bir kontrol seti var.
2. **Resimlere baktık:** Dig-MNIST'teki yazılar daha kalın ve büyük. 3 ile 7, 6 ile 9 birbirine çok benziyor.
3. **Veriyi hazırladık:** Pikselleri 0-1 arasına ölçekledik, resimleri (28, 28, 1) biçimine getirdik, %10'unu kontrol için ayırdık.
4. **Hocanın CNN'ini kurduk:** day12'deki yapı birebir: iki Conv2D + MaxPooling katmanı, Flatten, Dense(128). Sadece çıkışı 10 rakama göre Dense(10, softmax) yaptık.
5. **Eğittik:** 20 tur. Kaggle'ın T4 GPU'sunda XLA hatası çıktı, işlemcide (CPU) eğittik.
6. **Değerlendirdik:** Validation 0,9897, ama Dig-MNIST'te 0,7463. Model başka kişilerin el yazısında zorlanıyor.
7. **Gönderdik:** İlk sürüm internet açık olduğu için kabul edilmedi; interneti kapatıp yeniden kaydettik. Kaggle skoru 0,97320 private / 0,96980 public. Birincinin skoru 0,99600.

**Neden bu model:** Resim verisinde CNN, pikseller arasındaki çizgi ve kıvrım desenlerini yakalayabilen hocamızın derste gösterdiği yöntem.

**Önemli ders:** Kendi kontrol setimiz eğitimle aynı kaynaktan geldiği için iyimser kaldı (%99). Farklı kaynaktan gelen Dig-MNIST (%75) gerçek testteki düşüşü (%97) önceden haber verdi. Kontrol seti, gerçek testin ne kadar farklı olabileceğini yansıtmalı.

**Geliştirme fikri:** Zirvedeki takımlar veri artırma (resimleri döndürme, kaydırma, yakınlaştırma), Dropout ve daha derin ağlar kullandı. Bunlar hocanın kodlarının dışında olduğu için ödevde denemedik.
