1. Model Tahminlerinin Değerlendirilmesi
Örnek	Gerçek Sınıf	Tahmin	Güven	Sonuç
1	K	K	%93	✅ Doğru
2	L	K	%84	❌ Yanlış
3	O	O	%92	✅ Doğru
4	K	L	%55	❌ Yanlış
5	L	L	%95	✅ Doğru
6	O	K	%52	❌ Yanlış
Doğru tahminler: Örnek 1, 3, 5

Yanlış tahminler: Örnek 2, 4, 6

2. Doğruluk Oranı (Accuracy)
A
c
c
u
r
a
c
y
=
D
o
g
˘
r
u
 
t
a
h
m
i
n
 
s
a
y
ı
s
ı
T
o
p
l
a
m
 
o
¨
r
n
e
k
 
s
a
y
ı
s
ı
=
3
6
=
0,50
⇒
%
50
Accuracy= 
Toplam  
o
¨
 rnek sayısı
Do 
g
˘
​
 ru tahmin sayısı
​
 = 
6
3
​
 =0,50⇒%50
Modelin doğruluk oranı: %50

3. Kendi Hedef Sınıfım İçin Precision (Hedef: K)
Adım 1 – Tahmin edilen K örnekleri:

Örnek 1: Gerçek K, Tahmin K → Doğru

Örnek 2: Gerçek L, Tahmin K → Yanlış

Örnek 6: Gerçek O, Tahmin K → Yanlış

Adım 2 – Sayılar:

Tahmin K olan toplam örnek: 3

Bunlardan gerçekten K olan: 1

Adım 3 – Precision hesabı:

P
r
e
c
i
s
i
o
n
K
=
T
r
u
e
 
P
o
s
i
t
i
v
e
T
r
u
e
 
P
o
s
i
t
i
v
e
+
F
a
l
s
e
 
P
o
s
i
t
i
v
e
=
1
1
+
2
=
1
3
≈
0,333
Precision 
K
​
 = 
True Positive+False Positive
True Positive
​
 = 
1+2
1
​
 = 
3
1
​
 ≈0,333
Precision (K) ≈ %33,3

Yorum: Model “K” dediğinde yalnızca üçte birinde doğru çıkıyor; K sınıfı için güvenilirlik düşüktür.

(Ek bilgi için Recall:) Gerçek K olan örnekler: Örnek 1, 4 → doğru yakalanan 1 → Recall = 1/2 = %50.

4. Otomatik Kabul / İnsan Kontrolü (Eşik: %80)
Örnek	Güven	Karar
1	%93	Otomatik kabul
2	%84	Otomatik kabul
3	%92	Otomatik kabul
4	%55	İnsan kontrolü
5	%95	Otomatik kabul
6	%52	İnsan kontrolü
İnsan kontrolüne gönderilecek örnekler: Örnek 4 ve Örnek 6.

5. Yüksek Güven Skoruna Rağmen Yanlış Tahmin
Örnek 2: Gerçek sınıf L, tahmin K, güven %84.

Güven skoru %80 eşiğinin üzerinde olduğu için sistem tarafından otomatik kabul edilir; ancak tahmin yanlıştır.

6. Yüksek Güven Neden Her Zaman Doğru Değildir?
Aşırı özgüven (overconfidence): Model, yanlış olduğunda bile yüksek olasılık verebilir.

Kalibrasyon eksikliği: Güven skoru, gerçek doğruluk olasılığıyla tam örtüşmeyebilir.

Benzer sınıflar: K ve L görsel/tabela olarak birbirine benzeyebilir; model yanlış özelliğe yüksek ağırlık verebilir.

Eğitim verisi dengesizliği: Bir sınıfı daha sık gören model, ona yanlılık geliştirebilir.

Dağılım dışı örnekler: Test görüntüsü eğitimdekilerden farklıysa model yine de yüksek güven üretebilir.

Sonuç: Güven skoru tek başına doğruluk garantisi değildir; eşik + insan kontrolü + kalibrasyon birlikte kullanılmalıdır.
