# Movie Reviews (Duygu Analizi) - Anlatım Kartı

**Problem:** Rotten Tomatoes film eleştirilerinden alınan ifadelerin duygusunu 0 (çok olumsuz) ile 4 (çok olumlu) arasında tahmin etmek. 156.060 ifadeyle öğrenip 66.292 ifadeyi tahmin ediyoruz. NLP, 5 sınıflı sınıflandırma; metrik accuracy.

**Adım adım ne yaptık (yalnızca 6. ve 7. gün NLP derslerindeki kodlarla):**
1. **Veriyi tanıdık:** Cümleler önce bütün, sonra parçalar hâlinde verilmiş. Testte bir boş ifade var.
2. **Grafiklerle inceledik:** İfadelerin %51'i nötr. Kelime bulutlarında çok olumsuzlarda 'bad', 'worst', 'boring', çok olumlularda 'best', 'funny', 'great' öne çıkıyor.
3. **Hocanın Pipeline'larıyla denemeler yaptık (20.000 ifadelik örnekte):**
   - A. CountVectorizer + DecisionTree: 0,525
   - B. CountVectorizer + RandomForest: 0,558
   - C. TfidfVectorizer + SVC: 0,560
   - D. CountVectorizer + LogisticRegression: 0,580; MultinomialNB: 0,544
   - E. İkili kelime grupları (ngram 1,2): 0,583; stopwords atınca 0,579 ('not' da atıldığı için)
4. **Final model:** İkili kelime gruplu CountVectorizer + LogisticRegression, tüm veriyle eğitildi: accuracy 0,662; confusion matrix ve classification report ile incelendi.
5. **Rastgele bölmeyi sınadık:** Cümleye göre ayırınca doğruluk 0,592; rastgele bölme iyimser, çünkü aynı cümlenin parçaları iki tarafa da düşüyor.
6. **Modeli kaydettik, yeni cümlelerle denedik, Kaggle dosyasını hazırladık.**

**Neden bu model:** Hocanın gösterdiği Pipeline'lar arasında en yüksek doğruluğu verdi ve tüm veride hızlı çalışıyor (SVC bu büyüklükte saatler sürüyor).

**Önemli dersler:**
- Metinde 'not good' gibi kelime grupları tek kelimelerin söyleyemediğini söyler.
- Stopwords listesi duyguyu ters çeviren 'not' gibi kelimeleri de atabilir.
- Aynı cümleden gelen parçalar eğitim ve teste dağılınca skor olduğundan yüksek görünür.
