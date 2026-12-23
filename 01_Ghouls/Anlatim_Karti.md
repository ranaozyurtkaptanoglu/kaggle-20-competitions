# Ghouls, Goblins ve Ghosts - Anlatım Kartı

**Problem:** Kaggle'ın Cadılar Bayramı yarışması. 371 yaratığın ölçümlerinden türünü (Ghoul, Goblin, Ghost) öğrenip 529 yaratığın türünü tahmin etmek. Metrik: doğruluk (accuracy).

**Adım adım ne yaptık:**
1. **Veriyi tanıdık:** 371 satır, 4 ölçüm (kemik, çürümüş et, saç, ruh) ve renk. Eksik veri yok, üç tür eşit dağılmış.
2. **Grafiklerle türleri karşılaştırdık:** Ghost'lar kısa kemikli, kısa saçlı ve ruhsuz; Ghoul'lar en uzun saçlı ve en ruhlu. Goblin ikisinin arasında kaldığı için en zor tür.
3. **Rengi denedik:** Rengi ekleyince skor 0,773'ten 0,747'ye düştü. Renk türü ayırt etmiyor, çıkardık.
4. **Ölçekledik:** MinMaxScaler skoru 0,781'e çıkardı; en iyi kurgu bu oldu.
5. **Yeni özellik ürettik:** Ölçümleri çarptık ama skor 0,763'e düştü. Küçük veride fazla sütun ezbere yol açtı.
6. **Bir sütunu çıkardık:** Çürümüş et oranını çıkarınca skor 0,717'ye indi; en önemli sütunlardan biri.
7. **Modelleri karşılaştırdık (algo_test):** Logistic Regression 0,781 ile birinci. Ağaç modelleri ezberledi, BernoulliNB sürekli veride çöktü.
8. **Hataları inceledik:** Karışıklık matrisinde Goblin en çok karışan tür çıktı (f1 0,58).
9. **Final modeli kurup kaydettik:** Tüm veriyle Logistic Regression + ölçekleyici, joblib ile.
10. **Kaggle'a gönderdik:** Kaggle skoru: 0,73534 (geç gönderim; 5 bölme ortalamasında 0,781 beklenmişti)

**Neden bu model:** Veri küçük ve türler ölçümlerle düzgün ayrılıyor; en basit model en iyi sonucu verdi ve ezber yapmadı.

**Önemli ders:** Tek bir bölme şansa bağlı (0,72), 5 bölmenin ortalaması güvenilir (0,78).
