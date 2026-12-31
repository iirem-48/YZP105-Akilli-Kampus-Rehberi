

## 1. Model Tahminlerinin Değerlendirilmesi

| Örnek | Gerçek Sınıf | Tahmin | Güven Skoru | Sonuç |
|---|---|---|---|---|
| 1 | K | K | %93 | ✅ Doğru |
| 2 | L | K | %84 | ❌ Yanlış |
| 3 | O | O | %92 | ✅ Doğru |
| 4 | K | L | %55 | ❌ Yanlış |
| 5 | L | L | %95 | ✅ Doğru |
| 6 | O | K | %52 | ❌ Yanlış |

### Doğru Tahminler
- **Örnek 1:** Gerçek K, tahmin K → Doğru
- **Örnek 3:** Gerçek O, tahmin O → Doğru
- **Örnek 5:** Gerçek L, tahmin L → Doğru

### Yanlış Tahminler
- **Örnek 2:** Gerçek L, tahmin K → Yanlış
- **Örnek 4:** Gerçek K, tahmin L → Yanlış
- **Örnek 6:** Gerçek O, tahmin K → Yanlış

**Özet:** 6 örnekten 3’ü doğru, 3’ü yanlış tahmin edilmiştir.

---

## 2. Modelin Doğruluk Oranı (Accuracy)

Accuracy, modelin tüm örnekler içinde doğru tahmin etme oranıdır.

\[
Accuracy = \frac{Doğru\ tahmin\ sayısı}{Toplam\ örnek\ sayısı}
\]

\[
Accuracy = \frac{3}{6} = 0{,}50
\]

\[
Accuracy = \%50
\]

**Sonuç:** Modelin doğruluk oranı **%50**’dir. Yani model, test edilen 6 örnekten yalnızca 3’ünde doğru sınıfı tahmin etmiştir. Bu oran, modelin genel performansının orta düzeyde olduğunu ve iyileştirilmesi gerektiğini gösterir.

---

## 3. Kendi Hedef Sınıfım İçin Precision Değeri (Hedef: K)

Senaryomuzda hedef sınıf **K (Kütüphane)** olduğu için Precision değeri K sınıfı üzerinden hesaplanır.

Precision, modelin “K” olarak tahmin ettiği örneklerin ne kadarının gerçekten K olduğunu gösterir.

\[
Precision_K = \frac{True\ Positive}{True\ Positive + False\ Positive}
\]

### Adım 1 – Modelin “K” tahmin ettiği örnekler
- **Örnek 1:** Gerçek K, Tahmin K → Doğru (True Positive)
- **Örnek 2:** Gerçek L, Tahmin K → Yanlış (False Positive)
- **Örnek 6:** Gerçek O, Tahmin K → Yanlış (False Positive)

### Adım 2 – Sayıların belirlenmesi
- True Positive (TP): **1** (Örnek 1)
- False Positive (FP): **2** (Örnek 2 ve Örnek 6)
- Modelin “K” dediği toplam örnek sayısı: **3**

### Adım 3 – Precision hesabı

\[
Precision_K = \frac{1}{1+2} = \frac{1}{3}
\]

\[
Precision_K \approx 0{,}333
\]

\[
Precision_K \approx \%33{,}3
\]

**Sonuç:** K sınıfı için Precision değeri **yaklaşık %33,3**’tür.

### Yorum
Model “K” dediğinde yalnızca üçte birinde doğru çıkmaktadır. Yani modelin K sınıfına yaptığı tahminlerin büyük kısmı yanlıştır. Bu durum, K sınıfı için modelin güvenilirliğinin düşük olduğunu gösterir. Özellikle Örnek 2 ve Örnek 6’da model, K olmayan görüntüleri K olarak sınıflandırmıştır.

### Ek Bilgi – Recall (K sınıfı)
Gerçek sınıfı K olan örnekler:
- Örnek 1: Gerçek K, Tahmin K → Doğru
- Örnek 4: Gerçek K, Tahmin L → Yanlış

\[
Recall_K = \frac{True\ Positive}{True\ Positive + False\ Negative} = \frac{1}{1+1} = \frac{1}{2} = \%50
\]

K sınıfı için Recall **%50**’dir. Model, gerçekte K olan örneklerin yarısını yakalayabilmiştir.

---

## 4. Otomatik Kabul / İnsan Kontrolü (Güven Eşiği: %80)

Sistemde güven skoru **%80 ve üzeri** olan tahminler otomatik kabul edilir; **%80’in altındaki** tahminler insan kontrolüne gönderilir.

| Örnek | Güven Skoru | Karar |
|---|---|---|
| 1 | %93 | Otomatik kabul |
| 2 | %84 | Otomatik kabul |
| 3 | %92 | Otomatik kabul |
| 4 | %55 | **İnsan kontrolü** |
| 5 | %95 | Otomatik kabul |
| 6 | %52 | **İnsan kontrolü** |

**İnsan kontrolüne gönderilecek örnekler:** **Örnek 4** ve **Örnek 6**.

### Yorum
- Örnek 4’ün güven skoru %55’tir; eşiğin altında olduğu için insan kontrolüne gider.
- Örnek 6’nın güven skoru %52’dir; eşiğin altında olduğu için insan kontrolüne gider.
- Örnek 2’nin güven skoru %84’tür ve eşiğin üzerindedir; bu nedenle otomatik kabul edilir. Ancak bu tahmin yanlıştır. Bu durum, güven eşiğinin tek başına yeterli olmadığını gösterir.

---

## 5. Yüksek Güven Skoruna Rağmen Yanlış Tahmin

**Örnek 2:** Gerçek sınıf **L**, tahmin **K**, güven skoru **%84**.

Bu örnekte model, %84 gibi yüksek bir güven skoru üretmiştir. Güven skoru %80 eşiğinin üzerinde olduğu için sistem tarafından otomatik kabul edilir. Ancak tahmin **yanlıştır**; gerçek sınıf L iken model K demiştir.

**Sonuç:** Yüksek güven skoruna rağmen yanlış tahmin yapılan örnek **Örnek 2**’dir.

---

## 6. Yüksek Güven Skoru Neden Her Zaman Doğru Sonuç Anlamına Gelmez?

Yüksek güven skoru, modelin kendi tahminine ne kadar “emin” göründüğünü gösterir; ancak bu, tahminin gerçekten doğru olduğu anlamına gelmez. Bunun başlıca nedenleri şunlardır:

1. **Aşırı özgüven (overconfidence):** Model, yanlış olduğunda bile yüksek olasılık verebilir. Güven skoru, modelin iç hesaplamasına dayanır; gerçek doğruluk garantisi değildir.

2. **Kalibrasyon eksikliği:** Modelin ürettiği güven skoru ile gerçek doğruluk olasılığı tam olarak örtüşmeyebilir. Örneğin model “%84 eminim” dediğinde gerçekte bu tahminlerin yalnızca %60’ı doğru olabilir.

3. **Benzer sınıflar:** K ve L tabelaları görsel olarak birbirine benzeyebilir. Model, yanlış özelliklere yüksek ağırlık vererek yanlış sınıfa yüksek güven duyabilir. Örnek 2’de L görüntüsünü K olarak yorumlaması bu duruma örnektir.

4. **Eğitim verisi dengesizliği:** Model, eğitim sırasında bir sınıfı daha sık görmüşse o sınıfa yanlılık geliştirebilir ve yanlış tahminlerde bile yüksek güven üretebilir.

5. **Dağılım dışı örnekler:** Test görüntüsü, eğitim verisindekilerden farklı bir açı, ışık veya bulanıklık içeriyorsa model yine de yüksek güven skoru üretebilir; çünkü model belirsizliği doğru şekilde ölçemeyebilir.

6. **Güven skorunun yanlış yorumlanması:** Güven skoru bir olasılık tahminidir; kesinlik değildir. Yüksek skor, “modelin bu sınıfı seçme eğilimi yüksek” anlamına gelir, “bu sınıf kesinlikle doğru” anlamına gelmez.

**Sonuç:** Güven skoru tek başına doğruluk garantisi değildir. Bu nedenle sistemde güven eşiği, insan kontrolü, rota/kural doğrulama katmanı ve model kalibrasyonu birlikte kullanılmalıdır. Örnek 2’de olduğu gibi yüksek güvenli yanlış tahminler, otomatik kabul sistemlerinde risk oluşturur.
