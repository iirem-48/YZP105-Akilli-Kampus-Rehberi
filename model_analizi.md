# YZP105 – Akıllı Kampüs Rehberi
# Model Analizi ve Değerlendirme

## 1. Model Tahminlerinin Değerlendirilmesi

Modelin performansını değerlendirmek için altı farklı tabela örneği kullanılmıştır. Her örnekte gerçek sınıf, modelin tahmini ve tahmine ait güven skoru karşılaştırılmıştır.

| Örnek | Gerçek Sınıf | Tahmin | Güven Skoru | Sonuç |
|---|---|---|---|---|
| 1 | K | K | %93 | Doğru |
| 2 | L | K | %84 | Yanlış |
| 3 | O | O | %92 | Doğru |
| 4 | K | L | %55 | Yanlış |
| 5 | L | L | %95 | Doğru |
| 6 | O | K | %52 | Yanlış |

### Doğru Tahminler

- **Örnek 1:** Gerçek sınıf K, tahmin K → Doğru.
- **Örnek 3:** Gerçek sınıf O, tahmin O → Doğru.
- **Örnek 5:** Gerçek sınıf L, tahmin L → Doğru.

### Yanlış Tahminler

- **Örnek 2:** Gerçek sınıf L, tahmin K → Yanlış.
- **Örnek 4:** Gerçek sınıf K, tahmin L → Yanlış.
- **Örnek 6:** Gerçek sınıf O, tahmin K → Yanlış.

**Özet:** Toplam 6 örneğin 3'ü doğru, 3'ü yanlış sınıflandırılmıştır.

## 2. Modelin Doğruluk Oranı (Accuracy)

Accuracy, modelin yaptığı tüm tahminler içinde doğru tahminlerin oranını gösterir.

Formül:

\[
Accuracy = \frac{Doğru\ tahmin\ sayısı}{Toplam\ örnek\ sayısı}
\]

Hesaplama:

\[
Accuracy = \frac{3}{6} = 0{,}50
\]

\[
Accuracy = \%50
\]

**Sonuç:** Modelin doğruluk oranı %50'dir. Model, test edilen 6 örneğin yalnızca 3'ünü doğru sınıflandırmıştır. Bu sonuç, modelin genel performansının geliştirilmesi gerektiğini göstermektedir.

## 3. Hedef Sınıf İçin Precision Değeri (Hedef: K)

Öğrenci numarasının son rakamı çift olduğu için hedef sınıf **K (Kütüphane)** olarak belirlenmiştir. Bu nedenle Precision değeri K sınıfı üzerinden hesaplanmıştır.

Precision, modelin K olarak tahmin ettiği örneklerin ne kadarının gerçekten K olduğunu gösterir.

Formül:

\[
Precision_K = \frac{TP}{TP+FP}
\]

Burada:

- **True Positive (TP):** Gerçek sınıfı K olan ve model tarafından K tahmin edilen örnekler.
- **False Positive (FP):** Gerçek sınıfı K olmadığı hâlde model tarafından K tahmin edilen örnekler.

### Adım 1 – Modelin K olarak tahmin ettiği örnekler

- **Örnek 1:** Gerçek K, tahmin K → True Positive.
- **Örnek 2:** Gerçek L, tahmin K → False Positive.
- **Örnek 6:** Gerçek O, tahmin K → False Positive.

### Adım 2 – Değerlerin belirlenmesi

- True Positive (TP): **1**
- False Positive (FP): **2**
- K olarak tahmin edilen toplam örnek: **3**

### Adım 3 – Precision hesabı

\[
Precision_K = \frac{1}{1+2}
\]

\[
Precision_K = \frac{1}{3} \approx 0{,}333
\]

\[
Precision_K \approx \%33{,}3
\]

**Sonuç:** K sınıfı için Precision değeri yaklaşık %33,3'tür. Modelin K olarak tahmin ettiği her üç örnekten yalnızca biri gerçekten K sınıfına aittir. Bu durum, modelin K sınıfına yönelik tahminlerinde yanlış pozitiflerin fazla olduğunu göstermektedir.

### Ek Değerlendirme – K Sınıfı Recall

Recall, gerçekte K sınıfına ait olan örneklerin ne kadarının model tarafından doğru tespit edildiğini gösterir.

Gerçek sınıfı K olan örnekler:

- **Örnek 1:** Gerçek K, tahmin K → True Positive.
- **Örnek 4:** Gerçek K, tahmin L → False Negative.

Burada:

- True Positive (TP): 1
- False Negative (FN): 1

Formül:

\[
Recall_K = \frac{TP}{TP+FN}
\]

Hesaplama:

\[
Recall_K = \frac{1}{1+1} = \frac{1}{2}
\]

\[
Recall_K = \%50
\]

**Sonuç:** K sınıfı için Recall değeri %50'dir. Model, gerçekte K olan iki örnekten yalnızca birini doğru tespit edebilmiştir.

## 4. Otomatik Kabul ve İnsan Kontrolü (Güven Eşiği: %80)

Sistemde güven skoru **%80 ve üzeri** olan tahminler otomatik kabul edilir. Güven skoru **%80'in altında** kalan tahminler ise insan kontrolüne gönderilir.

| Örnek | Güven Skoru | Karar |
|---|---|---|
| 1 | %93 | Otomatik kabul |
| 2 | %84 | Otomatik kabul |
| 3 | %92 | Otomatik kabul |
| 4 | %55 | İnsan kontrolü |
| 5 | %95 | Otomatik kabul |
| 6 | %52 | İnsan kontrolü |

**İnsan kontrolüne gönderilecek örnekler: Örnek 4 ve Örnek 6.**

### Değerlendirme

- **Örnek 4:** Güven skoru %55 olduğu için %80 eşiğinin altında kalır ve insan kontrolüne gönderilir.
- **Örnek 6:** Güven skoru %52 olduğu için insan kontrolüne gönderilir.
- **Örnek 2:** Güven skoru %84 olduğu için otomatik kabul edilir. Ancak tahmin yanlış olduğu için bu örnek, güven eşiğinin tek başına yeterli olmadığını gösterir.

Bu nedenle sistemde otomatik kabul mekanizması kullanılırken yüksek güven skorlarının da hatalı olabileceği dikkate alınmalıdır.

## 5. Yüksek Güven Skoruna Rağmen Yanlış Tahmin

Bu çalışmada yüksek güven skoruyla yapılan yanlış tahmine **Örnek 2** verilebilir.

- **Gerçek sınıf:** L (Laboratuvar)
- **Modelin tahmini:** K (Kütüphane)
- **Güven skoru:** %84

Model, bu örnekte %84 güven skoru üretmiştir. Bu değer belirlenen %80 eşiğinin üzerinde olduğu için tahmin otomatik kabul edilmektedir. Ancak gerçek sınıf L olduğu hâlde model K tahmini yapmıştır.

**Sonuç:** Örnek 2, modelin yüksek güven skoruna rağmen yanlış sınıflandırma yapabileceğini göstermektedir.

## 6. Yüksek Güven Skoru Neden Her Zaman Doğru Sonuç Anlamına Gelmez?

Yüksek güven skoru, modelin yaptığı tahmine ne kadar güvendiğini gösteren bir değerdir. Ancak bu değer tahminin kesinlikle doğru olduğunu garanti etmez.

Bunun başlıca nedenleri şunlardır:

1. **Aşırı özgüven (Overconfidence):** Model, yanlış tahmin yaptığı durumlarda bile yüksek güven skoru üretebilir.

2. **Kalibrasyon eksikliği:** Modelin verdiği güven skorları ile gerçek doğruluk oranı her zaman örtüşmeyebilir. Örneğin %80 güvenle yapılan tahminlerin tamamı doğru olmak zorunda değildir.

3. **Benzer sınıflar:** K ve L gibi görsel olarak birbirine benzeyen tabelalar model tarafından karıştırılabilir. Örnek 2'de gerçek sınıf L iken modelin K tahmini yapması buna örnektir.

4. **Eğitim verisinin dengesizliği:** Eğitim veri setinde bazı sınıflar diğerlerinden daha fazla bulunuyorsa model belirli sınıflara yönelik yanlılık geliştirebilir.

5. **Eğitim ve test verilerinin farklılığı:** Test görüntülerinin ışık, açı, mesafe veya görüntü kalitesi bakımından eğitim verilerinden farklı olması yanlış tahminlere yol açabilir.

6. **Güven skorunun yanlış yorumlanması:** Güven skoru kesinlik anlamına gelmez. Modelin yüksek bir skor üretmesi, tahminin mutlaka doğru olduğu anlamına gelmez.

**Sonuç:** Güven skoru tek başına doğruluk garantisi değildir. Bu nedenle kampüs rehberi sisteminde güven eşiği, insan kontrolü ve kural tabanlı doğrulama mekanizmaları birlikte kullanılmalıdır. Özellikle Örnek 2'de görüldüğü gibi yüksek güvenli yanlış tahminler, otomatik kabul sistemlerinde risk oluşturabilir.

## 7. Genel Değerlendirme

Yapılan değerlendirmede modelin genel doğruluk oranı %50, K sınıfı Precision değeri %33,3 ve K sınıfı Recall değeri %50 olarak hesaplanmıştır.

Güven eşiği %80 olarak belirlendiğinde Örnek 4 ve Örnek 6 insan kontrolüne yönlendirilirken Örnek 2 yüksek güven skoruna rağmen yanlış tahmin edilmiştir.

Bu sonuçlar, modelin yalnızca güven skoruna göre değerlendirilmesinin yeterli olmadığını göstermektedir. Kampüs rehberinin daha güvenilir çalışabilmesi için model performansının geliştirilmesi, tahminlerin doğrulanması ve gerektiğinde insan kontrolüne başvurulması gerekmektedir.
