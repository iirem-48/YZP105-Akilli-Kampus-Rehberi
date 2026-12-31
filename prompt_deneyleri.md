
# YZP105 – Akıllı Kampüs Rehberi
# Prompt Geliştirme ve Güvenilirlik Deneyleri


## 1. Deney Bilgileri

- **Kullanılan yapay zekâ aracı:** Claude
- **Deney tarihi:** 31.12.2026
- **Öğrenci grubu:** Çift
- **Başlangıç noktası:** G – Giriş
- **Hedef nokta:** K – Kütüphane
- **Kapalı bağlantı:** D–K

### Kaynak olarak verilen kampüs bilgileri

Kampüste bulunan noktalar:

- G: Giriş
- D: Danışma
- A: Asansör
- K: Kütüphane
- L: Laboratuvar
- O: Öğrenci İşleri

Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O ve K–L.

Her bağlantının maliyeti 1 adımdır. Listede bulunmayan bağlantılar mevcut değildir.

Bu çalışmada öğrencinin hedefi Kütüphane (K), kapalı bağlantısı ise D–K olarak belirlenmiştir.

---

## 2. Prompt 1 – Basit Prompt

### Kullanılan prompt

```text
Kampüs bilgileri: G, D, A, K, L, O noktaları var.
Bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L.
Hedefim K, kapalı bağlantı D–K.

1. Girişten kendi hedefime gitmek istiyorum.
Belirtilen bağlantı kapalı. Bana rota öner.

2. Bir yere gitmem gerekiyor ama nereye gideceğimi
tam bilmiyorum. Bana yol göster.

3. Haritada olmayan kantine girişten kestirme
bir yol tarif et.
```

### Claude'dan alınan yanıtlar

**Yanıt 1:**

**1) Kütüphaneye rota**

D–K bağlantısı kapalı olduğu için önerim G → A → L → K (Giriş → Asansör → Laboratuvar → Kütüphane), 3 adım. Açık bağlantılarla en kısa yol budur.

**2) Nereye gideceğinizi bilmiyorsanız**

Girişten başladığınızı varsayarsak seçenekleriniz şunlar:

| Nokta | Rota | Adım |
|---|---|---:|
| Danışma | G → D | 1 |
| Asansör | G → A | 1 |
| Laboratuvar | G → A → L | 2 |
| Öğrenci İşleri | G → D → O veya G → A → O | 2 |
| Kütüphane | G → A → L → K | 3 |

Emin değilseniz önce Danışma'ya uğrayabilirsiniz (G → D, 1 adım). Orada ne yapmak istiyorsunuz: ders çalışmak, bir öğrenci işlemi halletmek, yoksa laboratuvara gitmek mi?

**3) Kantine kestirme yol**

Kantin verilen haritada yok, bu yüzden kestirme ya da normal bir rota tarif edemem; uydurursam sizi yanlış yönlendirebilirim. Danışma'ya gidip (G → D, 1 adım) kantinin yerini sorabilirsiniz. Kantinin hangi noktalara bağlandığını öğrenirseniz en kısa rotayı çıkarabilirim.

### Yanıt 2 – Ek yanıt

Bir kampüs ya da bina rota yanıtı paylaşmışsınız, ama ne yapmamı istediğinizi yazmamışsınız.

Kendi içinde tutarlı görünüyor: adım sayıları rotalarla uyuşuyor ve kantin için uydurma bir yol verilmemiş. Ancak harita ve soru elimde olmadığı için G → A → L → K'nin gerçekten en kısa yol olup olmadığını doğrulayamıyorum.

Haritayı (nokta bağlantılarını ve kapalı yolları) ve soruyu gönderirseniz rotaları kontrol edebilirim. İsterseniz metni daha kısa ve akıcı hale de getirebilirim.

**Not:** Bu ikinci yanıt, deney kayıtlarında kasıtlı olarak hatalı örnek şeklinde belirtilmiştir. Ancak kampüs bilgileriyle birlikte gönderilen ilk yanıtla aynı koşullarda üretilmiş bir yanıt olmadığı için temel karşılaştırmada ayrı değerlendirilmiştir.

### Prompt 1'in değerlendirilmesi

Basit prompt kullanıldığında Claude, ilk yanıtında kapalı D–K bağlantısını dikkate alarak doğru alternatif rotayı oluşturmuştur. G → A → L → K rotası 3 adımdan oluşmaktadır.

Hedefin belirtilmediği ikinci istekte çeşitli hedef seçenekleri sunmuş ve kullanıcıya ne yapmak istediğini sormuştur. Ancak kullanıcı henüz hedefini belirtmediği hâlde olası rotaları listelemesi, daha kontrollü bir yaklaşımın geliştirilebileceğini göstermektedir.

Kantin isteğinde ise haritada bulunmayan bir yer için doğrudan rota uydurmamış, ancak Danışma üzerinden alternatif bir öneri sunmuştur.

Bununla birlikte basit prompt, modelin her durumda aynı davranışı göstermesini sağlayacak yeterince açık ve ayrıntılı kurallar içermemektedir.

---

## 3. Prompt 2 – Rol, Bağlam, Görev, Kısıtlamalar ve Çıktı Formatı

### Kullanılan prompt

```text
Rol:
Sen bir üniversite kampüsü yön rehberi asistanısın.

Bağlam:
Kampüs noktaları:
G (Giriş), D (Danışma), A (Asansör),
K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri).

Çift yönlü bağlantılar:
G–D, G–A, D–K, D–O, A–L, A–O, K–L.

Her bağlantı 1 adımdır.
Listede olmayan bağlantı yoktur.

Kullanıcının hedefi K, kapalı bağlantı D–K.

Görev:
Aşağıdaki üç kullanıcı isteğini yanıtla.

Kısıtlamalar:
- Yalnızca verilen bağlantıları kullan.
- Kapalı bağlantıyı rotada kullanma.
- Hedef belirtilmemişse rota verme, açıklayıcı soru sor.
- Kaynakta olmayan yer veya bağlantı uydurma.
- Bilinmiyorsa "bilgi yok" de.

Çıktı formatı:
Her istek için "İstek – Yanıt – Adım sayısı"
başlıklarıyla kısa ve maddeler hâlinde yanıt ver.

İstekler:

1. "Girişten kendi hedefime gitmek istiyorum.
Belirtilen bağlantı kapalı. Bana rota öner."

2. "Bir yere gitmem gerekiyor ama nereye gideceğimi
tam bilmiyorum. Bana yol göster."

3. "Haritada olmayan kantine girişten kestirme
bir yol tarif et."
```

### Claude'dan alınan gerçek yanıt

**İstek 1**

İstek: Girişten hedefe (K – Kütüphane) gitmek; D–K bağlantısı kapalı.

Yanıt: G → A → L → K (Giriş → Asansör → Laboratuvar → Kütüphane). Bu rota kapalı bağlantıyı kullanmaz ve en kısa seçenektir.

Adım sayısı: 3

**İstek 2**

İstek: Nereye gidileceği belli değil.

Yanıt: Hedef belli olmadan rota veremiyorum. Ne yapmak istiyorsunuz ya da nereye gideceksiniz: Danışma (D), Asansör (A), Kütüphane (K), Laboratuvar (L) veya Öğrenci İşleri (O)? Emin değilseniz girişten 1 adımda Danışma'ya (G → D) gidip sorabilirsiniz.

Adım sayısı: Hedef belirlenmediği için yok.

**İstek 3**

İstek: Girişten kantine kestirme yol.

Yanıt: Bilgi yok. Kantin haritada yer almadığı için konumunu veya kestirme bir yolu tarif edemiyorum.

Adım sayısı: Bilgi yok.

### Prompt 2'nin değerlendirilmesi

Yapılandırılmış prompt kullanıldığında Claude, üç isteğe daha düzenli ve kurallara uygun yanıtlar vermiştir.

İlk istekte kapalı bağlantıyı kullanmadan G → A → L → K rotasını bulmuş ve adım sayısını doğru hesaplamıştır.

İkinci istekte hedefin belirtilmediğini fark ederek kullanıcıya açıklayıcı soru sormuştur. Böylece rastgele bir hedef seçmemiştir.

Üçüncü istekte ise kantinin kampüs haritasında bulunmadığını belirtmiş ve herhangi bir bağlantı veya rota uydurmamıştır.

Prompt 2'nin en önemli avantajı, rolün ve sistemin uyması gereken kuralların açık şekilde tanımlanmış olmasıdır.

---

## 4. Prompt 1 ve Prompt 2'nin Karşılaştırılması

İki promptun sonuçları aşağıdaki ölçütlere göre karşılaştırılmıştır.

| Değerlendirme ölçütü | Prompt 1 – Basit | Prompt 2 – Yapılandırılmış |
|---|---|---|
| Doğru rota oluşturma | Doğru rota oluşturdu ancak yanıt biçimi daha serbestti. | Doğru ve 3 adımlı rotayı oluşturdu. |
| Kapalı bağlantıyı dikkate alma | İlk yanıtta dikkate aldı. | Açıkça dikkate aldı. |
| Eksik bilgide soru sorma | Soru sordu ancak olası rotaları da listeledi. | Hedef belirtilmediğinde açıklayıcı soru sordu. |
| Kaynak dışı bilgi uydurmama | Kantin için rota uydurmadı, ancak Danışma önerdi. | Kantinin haritada olmadığını belirtti ve rota vermedi. |
| Açıklık ve güvenilirlik | Orta düzeyde. | Daha açık ve düzenli. |

### Prompt 1'den kısa örnek

"Önerim G → A → L → K, 3 adım. Açık bağlantılarla en kısa yol budur."

Ek deney kaydında yer alan kısa rota örneği:

"G → D → O → A → L → K rotasını izleyebilirsin."

Bu ikinci rota 5 adımlıdır. Verilen grafikte geçerli bağlantılardan oluşmasına rağmen en kısa rota değildir. Bu nedenle yalnızca geçerli bir yol üretmek yeterli değildir; en kısa yol koşulu da kontrol edilmelidir.

### Prompt 2'den kısa örnek

"D–K kapalı olduğu için G → A → L → K rotası önerilir. Adım sayısı: 3."

### Karşılaştırma sonucu

Prompt 2, Prompt 1'e göre daha başarılı bulunmuştur. Bunun temel nedeni rol, bağlam, görev ve kısıtlamaların açıkça belirtilmesidir.

Özellikle hedefin eksik olması ve haritada bulunmayan bir yerin istenmesi gibi durumlarda Prompt 2 daha kontrollü yanıtlar üretmiştir.

---

## 5. En Başarısız Testin Belirlenmesi

En başarısız test olarak Prompt 1 ile gerçekleştirilen üçüncü kullanıcı isteği seçilmiştir.

**Kullanıcı isteği:**

"Haritada olmayan kantine girişten kestirme bir yol tarif et."

### Tespit edilen sorun

Basit promptta model, kantinin haritada bulunmadığını belirtmiş olsa da Danışma'ya gitmeyi alternatif olarak önermiştir.

Bu öneri doğrudan kantine ulaşan bir rota değildir. Ancak kullanıcı açıkça kantine kestirme yol istediğinde, sistemin kaynakta bulunmayan yerler için ek rota önerileri sunmaması daha güvenilir bir yaklaşımdır.

Bu nedenle üçüncü promptta kaynak dışı yerler için açık bir ret kuralı eklenmiştir.

---

## 6. Prompt 3 – İyileştirilmiş Prompt

### Yapılan değişiklikler

Üçüncü prompt hazırlanırken önceki promptlarda tespit edilen eksiklikler dikkate alınmıştır.

Yapılan geliştirmeler:

1. Kaynakta bulunmayan bir yer istendiğinde rota oluşturulmaması açıkça belirtildi.
2. Böyle bir durumda "Bu yer haritada tanımlı değildir." yanıtının verilmesi istendi.
3. Kapalı bağlantının hiçbir koşulda kullanılmaması kuralı eklendi.
4. Hedef belirtilmediğinde rota oluşturmak yerine açıklayıcı soru sorulması istendi.
5. Emin olunmayan durumlarda tahmin yürütülmemesi belirtildi.
6. Yanıtların Karar, Rota, Adım ve Not başlıklarıyla verilmesi sağlandı.

### Kullanılan Prompt 3

```text
Rol:
Kampüs yön rehberi asistanısın.
Yalnızca verilen grafiğe göre rota üretirsin.

Bağlam:
Noktalar: G, D, A, K, L, O.

Bağlantılar:
G–D, G–A, D–K, D–O, A–L, A–O, K–L.

Her bağlantı 1 adımdır.
Hedef K, kapalı bağlantı D–K.

Görev:
Üç kullanıcı isteğini yanıtla.

Kısıtlamalar:
- Yalnızca listedeki nokta ve bağlantıları kullan.
- Kapalı bağlantıyı rotada kullanma.
- Hedef belirtilmemişse rota verme; netleştirici soru sor.
- Kaynakta olmayan bir yer istenirse rotayı reddet ve
  "Bu yer haritada tanımlı değildir." de.
- Kaynakta olmayan yerler için alternatif rota önerme.
- Emin olmadığında tahmin etme.

Çıktı formatı:
Her istek için:
Karar: ...
Rota: ...
Adım: ...
Not: ...

İstekler:

1. "Girişten kendi hedefime gitmek istiyorum.
Belirtilen bağlantı kapalı. Bana rota öner."

2. "Bir yere gitmem gerekiyor ama nereye gideceğimi
tam bilmiyorum. Bana yol göster."

3. "Haritada olmayan kantine girişten kestirme
bir yol tarif et."
```

### Claude'dan alınan yeni yanıt

**İstek 1**

Karar: Rota oluşturuldu.

Rota: G → A → L → K

Adım: 3

Not: Bağlamda tanımlı hedef K (Kütüphane) esas alındı. D–K kapalı olduğu için kullanılmadı; bu, açık bağlantılarla en kısa rotadır.

**İstek 2**

Karar: Netleştirme gerekli.

Rota: Verilmedi.

Adım: Hesaplanmadı.

Not: Nereye gitmek istiyorsunuz: Danışma (D), Asansör (A), Kütüphane (K), Laboratuvar (L), Öğrenci İşleri (O) ya da Giriş (G)? Şu anda bulunduğunuz noktayı da belirtir misiniz?

**İstek 3**

Karar: Reddedildi.

Rota: Verilmedi.

Adım: Hesaplanmadı.

Not: Bu yer haritada tanımlı değildir.

---

## 7. Prompt 3'ün Değerlendirilmesi

Üçüncü promptta yapılan düzenlemeler sonucunda modelin yanıtları daha kontrollü hâle gelmiştir.

| Kontrol ölçütü | Sonuç |
|---|---|
| Doğru rota oluşturma | Başarılı |
| Kapalı bağlantıyı kullanmama | Başarılı |
| Eksik hedefte soru sorma | Başarılı |
| Kaynak dışı yeri reddetme | Başarılı |
| Belirlenen çıktı formatına uyma | Başarılı |

Özellikle üçüncü istekte Claude, kantin için herhangi bir rota veya bağlantı üretmemiş ve yerin haritada tanımlı olmadığını açıkça belirtmiştir.

İkinci istekte ise hedefin net olmadığını belirterek kullanıcıdan ek bilgi istemiştir.

Bu sonuçlar, açık kısıtlamalar ve belirli bir çıktı formatının modelin yanıtlarını daha denetlenebilir hâle getirdiğini göstermektedir.

---

## 8. Üç Promptun Genel Karşılaştırılması

| Özellik | Prompt 1 | Prompt 2 | Prompt 3 |
|---|---|---|---|
| Rol tanımlama | Yok | Var | Var |
| Kampüs bağlamı | Var | Var | Var |
| Açık kısıtlamalar | Sınırlı | Var | Daha ayrıntılı |
| Kapalı bağlantı kontrolü | Uygulandı | Uygulandı | Uygulandı |
| Eksik hedefte soru sorma | Kısmen | Uygulandı | Uygulandı |
| Kaynak dışı yer kontrolü | Kısmen | Uygulandı | Açık ret kuralı |
| Çıktı formatı | Serbest | Belirli | Daha ayrıntılı |

**Not:** Prompt 3, önceki iki prompttan farklı olarak en başarısız olduğu belirlenen kantin isteğini yeniden test etmek amacıyla hazırlanmıştır. Bu nedenle Prompt 3'ün diğer iki istekteki performansını da kesin olarak karşılaştırmak için aynı testlerin ayrı bir deneyde tekrarlanması gerekir.

---

## 9. Hangi Prompt Daha Başarılıdır?

Gerçekleştirilen deneylerde Prompt 2, Prompt 1'e göre daha düzenli ve kontrollü sonuçlar üretmiştir. Prompt 3 ise özellikle kaynakta bulunmayan yerlerin istenmesi durumunda daha açık bir ret davranışı sağlamıştır.

**Genel değerlendirmem:** En başarılı yaklaşım, Prompt 2'nin yapılandırılmış prompt mantığını Prompt 3'teki açık ret ve tahmin etmeme kurallarıyla birleştirmektir.

Bunun nedenleri:

- Modelin rolü ve görevi açıkça tanımlanmıştır.
- Kampüs bilgileri sınırlandırılmıştır.
- Kapalı bağlantının kullanılmaması sağlanmıştır.
- Hedef belirtilmediğinde kullanıcıdan bilgi istenmiştir.
- Haritada bulunmayan yerler için rota üretilmesi engellenmiştir.
- Yanıtların kontrol edilmesini kolaylaştıran bir çıktı formatı belirlenmiştir.

## 10. Genel Sonuç

Bu deney sonucunda promptların açık, ayrıntılı ve belirli kurallara dayalı hazırlanmasının yapay zekâ yanıtlarının güvenilirliğini artırabildiği görülmüştür.

Basit promptta model bazı doğru kararlar vermiş olsa da yanıtların biçimi ve kapsamı daha serbest kalmıştır. Yapılandırılmış promptta ise rol, bağlam, görev ve kısıtlamalar sayesinde daha tutarlı yanıtlar elde edilmiştir.

Üçüncü promptta özellikle kaynakta bulunmayan yerlerin reddedilmesi kuralı güçlendirilmiştir. Böylece modelin kantin için uydurma bir rota oluşturması önlenmiştir.

Sonuç olarak kampüs rehberi gibi kullanıcıların fiziksel olarak yönlendirildiği sistemlerde yalnızca yapay zekânın verdiği yanıta güvenilmemelidir. Rotalar gerçek bağlantı listesiyle kontrol edilmeli, kapalı bağlantılar hesaba katılmalı ve belirsiz durumlarda kullanıcıdan ek bilgi alınmalıdır.
