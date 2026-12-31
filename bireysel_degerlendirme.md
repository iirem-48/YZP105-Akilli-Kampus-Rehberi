# YZP105 – Akıllı Kampüs Rehberi
# Bireysel Değerlendirme

## 1. Tabela Tanıma İşlemi İçin Hangi Makine Öğrenmesi Türü Kullanılabilir?

Kampüsteki yön tabelalarının tanınması, temel olarak bir **görüntü sınıflandırma** problemidir. Sistemin girdisi tabela görüntüsü, çıktısı ise tabelanın hangi sınıfa ait olduğudur. Örneğin Kütüphane (K), Laboratuvar (L), Öğrenci İşleri (O), Giriş (G), Danışma (D) ve Asansör (A) sınıfları arasında ayrım yapılması beklenir.

Bu problem için en uygun yaklaşım **denetimli öğrenmedir (Supervised Learning)**. Çünkü her tabela görüntüsünün hangi sınıfa ait olduğu önceden etiketlenebilir. Model, etiketli örneklerden özellikleri öğrenerek daha önce görmediği tabelaları sınıflandırabilir.

Alt yöntem olarak **derin öğrenme (Deep Learning)** ve özellikle **Evrişimli Sinir Ağları (CNN – Convolutional Neural Network)** kullanılabilir. CNN modelleri görüntülerdeki kenar, köşe, renk, yazı biçimi ve doku gibi özellikleri otomatik olarak öğrenir. Böylece tabelaların farklı açılarda, ışık koşullarında ve mesafelerde çekilmiş görüntüleri tanınabilir.

Alternatif olarak klasik makine öğrenmesi yöntemleri de kullanılabilir:

- Elle çıkarılmış görüntü özellikleri ve SVM
- Renk ve kenar özellikleri ile Random Forest
- HOG veya SIFT gibi özellik çıkarıcılar ve sınıflandırıcılar

Ancak bu yöntemlerde özelliklerin belirlenmesi daha fazla insan emeği gerektirebilir.

Bu senaryoda hedef sınıf Kütüphane (K) olduğu için modelin özellikle K, L ve O sınıflarını doğru ayırt etmesi önemlidir. Modelin başarısı yalnızca Accuracy ile değil, Precision, Recall ve F1-score gibi metriklerle de değerlendirilmelidir.

## 2. CNN ve Aktarımlı Öğrenme Bu Sistemde Nasıl Kullanılabilir?

### CNN'in Kullanımı

CNN, tabela görüntülerinden otomatik olarak özellik çıkararak sınıflandırma yapabilir. Temel katmanların görevleri şöyledir:

- **Evrişim katmanları (Convolution):** Görüntüdeki kenarları, yazı biçimlerini, renk geçişlerini ve desenleri algılar.
- **Havuzlama katmanları (Pooling):** Görüntünün boyutunu küçültürken önemli özelliklerin korunmasına yardımcı olur.
- **Tam bağlantılı katmanlar (Fully Connected):** Öğrenilen özellikleri sınıf kararına dönüştürür.
- **Çıkış katmanı:** K, L, O, G, D ve A gibi sınıflar için olasılık değerleri üretir.

Kampüs tabelaları için CNN modeli şu aşamalarla eğitilebilir:

1. Kampüsteki yön tabelalarının görüntüleri toplanır.
2. Her görüntü ait olduğu sınıfa göre etiketlenir.
3. Görüntüler eğitim, doğrulama ve test kümelerine ayrılır.
4. Model eğitim verileriyle eğitilir.
5. Test verileri üzerinde tahminler yapılır ve performans metrikleri hesaplanır.

### Aktarımlı Öğrenmenin Kullanımı

Aktarımlı öğrenme (Transfer Learning), daha önce büyük veri setleriyle eğitilmiş bir modelin öğrendiği özelliklerin yeni bir probleme aktarılmasıdır. Kampüs tabelalarına ait veri seti sınırlı olduğunda bu yöntem avantaj sağlayabilir.

Uygulama aşamaları:

1. ImageNet gibi büyük veri setlerinde eğitilmiş ResNet, MobileNet veya EfficientNet gibi bir model seçilir.
2. Modelin önceden eğitilmiş katmanları başlangıçta dondurulur.
3. Son sınıflandırma katmanı kampüs tabelalarının sınıflarına göre düzenlenir.
4. Model kampüs tabelası görüntüleriyle eğitilir ve gerekirse ince ayar (Fine-tuning) yapılır.
5. Model test edilir ve yanlış sınıflandırmalar incelenir.

Aktarımlı öğrenmenin avantajları:

- Daha az eğitim verisiyle başarılı sonuçlar elde edilebilir.
- Eğitim süresi kısalabilir.
- Önceden öğrenilmiş görüntü özelliklerinden yararlanılır.

Bu senaryoda özellikle Kütüphane (K) ve Laboratuvar (L) gibi sınıfların karıştırılmaması önemlidir. Ancak modelin güven puanı yüksek olsa bile yanlış tahmin yapabileceği unutulmamalıdır. Bu nedenle düşük güvenli veya kritik tahminler insan kontrolüne yönlendirilmelidir.

## 3. 1966 Yılında Geliştirilen ELIZA ile Günümüz Büyük Dil Modelleri Arasındaki Temel Fark Nedir?

ELIZA, 1966 yılında geliştirilen ve kural tabanlı çalışan erken dönem sohbet programlarından biridir. Kullanıcının yazdığı metindeki anahtar kelimeleri yakalar ve önceden tanımlanmış kalıplara göre yanıt üretir. Gerçek anlamda öğrenme gerçekleştirmez ve günümüz büyük dil modelleri gibi geniş bağlam ilişkilerini modelleyemez.

Günümüz büyük dil modelleri (LLM) ise büyük metin veri kümeleri üzerinde eğitilen sinir ağı tabanlı modellerdir. Kelimeler arasındaki ilişkileri ve bağlamı öğrenerek farklı konularda yeni yanıtlar oluşturabilirler.

| Özellik | ELIZA (1966) | Günümüz LLM'leri |
|---|---|---|
| Çalışma prensibi | Kural ve kalıp eşleştirme | Sinir ağı tabanlı dil modelleme |
| Anlamlandırma | Çok sınırlı | Bağlamı istatistiksel olarak modelleyebilir |
| Öğrenme | Önceden tanımlanmış kurallar | Büyük veriyle ön eğitim ve ek uyarlama |
| Esneklik | Sınırlı | Farklı konularda yanıt üretebilir |
| Bağlam | Yüzeysel | Daha geniş bağlamı değerlendirebilir |
| Hata riski | Kalıp ve kural sınırlamaları | Halüsinasyon ve yanlış bilgi üretimi |
| Denetlenebilirlik | Kuralları daha kolay incelenebilir | Davranışı daha karmaşıktır |

Temel fark, ELIZA'nın önceden belirlenmiş kurallara göre yanıt üretmesi; günümüz LLM'lerinin ise öğrendikleri dil örüntülerinden yararlanarak yeni yanıtlar oluşturmasıdır.

Kampüs rehberi açısından bu fark önemlidir. LLM'ler kullanıcıların doğal dildeki sorularını anlamada esneklik sağlarken yanlış rota veya kaynakta bulunmayan bilgi üretme riski taşır. Bu nedenle rota hesaplama ve kapalı bağlantı kontrolü gibi işlemler kesin kurallarla doğrulanmalıdır.

## 4. Kampüs Rehberinde Hangi Durumlarda Kural Tabanlı Sistemler Tercih Edilebilir?

Kural tabanlı sistemler, davranışın önceden tanımlanabildiği ve kesinlik gerektiren durumlarda tercih edilmelidir.

Kampüs rehberi senaryosunda bu durumlar şunlardır:

1. **Sabit kampüs haritası:** Noktalar ve bağlantılar belliyse rota hesabı BFS gibi algoritmalarla yapılabilir. Böylece modelin yanlış bağlantı oluşturması önlenir.

2. **Kapalı bağlantılar:** D–K bağlantısı kapalı olarak tanımlanabilir. Sistem bu bağlantıyı rota hesabından çıkararak alternatif yolu bulabilir.

3. **Hedefin belirtilmemesi:** Kullanıcı nereye gitmek istediğini belirtmediğinde sistem tahmin yürütmek yerine açıklayıcı soru sormalıdır.

4. **Haritada bulunmayan yerler:** Kullanıcı haritada olmayan kantin gibi bir konum için rota istediğinde sistem bu yerin haritada tanımlı olmadığını belirtmelidir.

5. **Güvenlik gerektiren yönlendirmeler:** Acil çıkışlar, kapalı alanlar ve engelli erişimi gibi konularda önceden tanımlanmış kurallar kullanılmalıdır.

6. **Hızlı ve tutarlı karar verme:** Sabit kurallar ve algoritmalar, aynı koşullarda aynı sonucu üreterek kararların tutarlı olmasını sağlar.

7. **Hibrit sistem kullanımı:** Kullanıcının doğal dildeki sorularını anlamak için LLM; rota hesaplama, kapalı bağlantı kontrolü ve güvenlik doğrulaması için kural tabanlı sistem kullanılabilir.

Kural tabanlı sistemler belirsiz ve serbest ifadeleri anlamada sınırlı kalabilir. Bu nedenle kampüs rehberinde LLM ile kural tabanlı doğrulama mekanizmasının birlikte kullanılması daha uygun olacaktır.

## 5. Yapay Zekânın Yanlış Yönlendirme Yapması Nasıl Önlenebilir?

Kampüs rehberi fiziksel yönlendirme yapan bir sistem olduğu için yanlış bilgi vermesi kullanıcıların yanlış yere gitmesine neden olabilir. Bu riski azaltmak için aşağıdaki önlemler alınabilir:

1. **Kaynak sınırlaması:** Model yalnızca kendisine verilen kampüs haritasını ve doğrulanmış bilgileri kullanmalıdır.
2. **Kısıtlı prompt:** Kaynakta olmayan bilgileri uydurmaması ve bilmediği durumlarda bunu açıkça belirtmesi istenmelidir.
3. **Rota doğrulama:** Modelin önerdiği rota, BFS gibi bir algoritmayla kontrol edilmelidir.
4. **Kapalı bağlantı kontrolü:** Önerilen rota kapalı D–K bağlantısını içeriyorsa rota kabul edilmemelidir.
5. **Güven eşiği:** Güven puanı %80'in altında kalan tahminler otomatik kabul edilmemeli ve insan kontrolüne gönderilmelidir.
6. **Ret davranışı:** Haritada bulunmayan bir yer sorulduğunda sistem rota üretmek yerine bu yerin haritada tanımlı olmadığını söylemelidir.
7. **Düzenli test:** Farklı kullanıcı istekleriyle sistem test edilmeli; yanlış yanıtlar ve beklenmeyen davranışlar incelenmelidir.
8. **Şeffaflık:** Kullanıcıya rotanın hangi bağlantılara göre oluşturulduğu ve varsa kapalı bağlantılar açıklanmalıdır.
9. **İnsan kontrolü:** Belirsiz, çelişkili veya kritik durumlarda insan değerlendirmesi yapılmalıdır.

Bu önlemler birlikte uygulandığında yanlış yönlendirme riski azaltılabilir. Yalnızca modelin güven puanına dayanmak yeterli değildir; algoritmik doğrulama ve insan kontrolü de gereklidir.

## 6. Kullanıcıların Kişisel Verilerini Korumak İçin Hangi Önlemler Alınmalıdır?

Kampüs rehberi sistemi kullanıcıdan konum, hedef, öğrenci numarası veya sorgu geçmişi gibi bilgiler alabilir. Bu bilgilerin korunması için aşağıdaki önlemler uygulanmalıdır:

1. **Veri minimizasyonu:** Yalnızca sistemin çalışması için gerekli bilgiler toplanmalıdır. Örneğin öğrenci numarasının tamamı gerekmiyorsa yalnızca gerekli olan son rakam kullanılmalıdır.
2. **Anonimleştirme:** Konum ve sorgu geçmişi mümkün olduğunca kişisel kimlik bilgileriyle ilişkilendirilmeden saklanmalıdır.
3. **Şifreleme:** Veriler aktarım sırasında ve depolanırken uygun şifreleme yöntemleriyle korunmalıdır.
4. **Erişim kontrolü:** Hassas verilere yalnızca yetkili kişilerin erişmesi sağlanmalıdır.
5. **KVKK uyumu:** Kişisel veriler yürürlükteki veri koruma mevzuatına uygun olarak işlenmeli ve kullanıcılar bilgilendirilmelidir.
6. **Saklama süresi:** Veriler yalnızca gerekli olduğu süre boyunca saklanmalı, süre sonunda güvenli biçimde silinmelidir.
7. **Üçüncü taraf hizmetleri:** Kullanılan yapay zekâ aracına gönderilen verilerin nasıl işlendiği kontrol edilmeli, gereksiz kişisel bilgiler paylaşılmamalıdır.
8. **Log güvenliği:** Sistem kayıtlarında öğrenci numarası ve kişisel bilgiler gibi hassas veriler açık biçimde tutulmamalıdır.
9. **Kullanıcı bilgilendirmesi:** Hangi verilerin, hangi amaçla toplandığı ve nasıl kullanıldığı kullanıcıya açıklanmalıdır.

Bu önlemler, kullanıcıların kişisel bilgilerinin korunmasına yardımcı olur. Kampüs rehberi gibi çok sayıda kişinin kullanabileceği bir sistemde veri güvenliği, doğru yönlendirme kadar önemlidir.

## 7. Gerçekleştirdiğim Deneylerde Karşılaştığım En Önemli Hata Nedir?

Deneylerde dikkatimi çeken en önemli sorun, modelin kullanıcı isteğine her zaman yeterince kontrollü ve açık biçimde yanıt vermemesidir. Özellikle haritada bulunmayan kantin için rota istenen test bu durumu göstermiştir.

Prompt 1'in gerçek çıktısında model, kantinin haritada bulunmadığını belirtmiş ve doğrudan kantine giden bir rota üretmemiştir. Ancak bunun yanında kullanıcıya Danışma'ya gitmesini alternatif olarak önermiştir. Bu öneri, kullanıcı aslında kantinin konumunu sormuşken gereksiz bir yönlendirme oluşturmuştur.

Bu durum, modelin kaynak dışı bir yer için doğrudan bilgi uydurmasından farklıdır. Buradaki temel eksiklik, kaynakta olmayan bir konum istendiğinde yalnızca açık ve kesin bir ret yanıtı vermesini sağlayacak kuralın Prompt 1'de yeterince belirgin olmamasıdır.

Bu sorunu azaltmak için promptlar aşamalı olarak geliştirilmiştir:

- **Prompt 1:** Basit yönergeler kullanılmıştır. Model bazı durumlarda gereğinden fazla açıklama yapmış ve kaynak dışı isteklerde alternatif öneriler sunmuştur.
- **Prompt 2:** Rol, bağlam, görev, kısıtlar ve çıktı formatı açıkça tanımlanmıştır. Modelin kapalı bağlantıyı dikkate alması ve hedef belirtilmediğinde açıklama istemesi sağlanmıştır.
- **Prompt 3:** Haritada bulunmayan yerler için açık ret kuralı eklenmiş, tahmin yürütmesi engellenmiş ve yanıt formatı “Karar / Rota / Adım / Not” şeklinde sabitlenmiştir.

Prompt 3'te kantin isteğine verilen yanıt, “Bu yer haritada tanımlı değildir” şeklinde olmuştur. Böylece sistemin kaynakta bulunmayan konumlar için rota üretmemesi daha açık hâle gelmiştir.

Bu deney, prompt tasarımında yalnızca modelden ne yapmasının istendiğinin değil, hangi durumlarda yanıt vermemesi gerektiğinin de belirtilmesinin önemli olduğunu göstermiştir.

## 8. Sistemin Hangi Durumlarda İnsan Kontrolüne İhtiyaç Duyacağını Açıklayınız.

Kampüs rehberi her durumda tamamen otomatik çalışmamalıdır. Bazı durumlarda insan kontrolü, sistemin güvenilirliğini artırmak için gereklidir.

İnsan kontrolü gerektirebilecek durumlar şunlardır:

1. **Düşük güven skoru:** Tabela tanıma modelinin güven puanı %80'in altındaysa tahmin otomatik kabul edilmemelidir. Bu çalışmada Örnek 4 (%55) ve Örnek 6 (%52) insan kontrolüne yönlendirilmiştir.

2. **Yüksek güvenli ancak hatalı tahmin:** Güven puanı yüksek olsa bile model yanlış tahmin yapabilir. Örnek 2'de model %84 güvenle yanlış sınıflandırma yapmıştır. Bu durum güven puanının tek başına yeterli olmadığını göstermektedir.

3. **Model ve rota algoritması arasında çelişki:** LLM tarafından önerilen rota, BFS ile hesaplanan geçerli rota veya kapalı bağlantı kurallarıyla uyuşmuyorsa öneri otomatik kabul edilmemelidir.

4. **Haritada bulunmayan konumlar:** Kantin gibi haritada tanımlanmamış bir yer sorulduğunda sistem rota uydurmamalıdır. Harita bilgilerinin güncellenmesi gerekiyorsa bu durum yetkili bir kişi tarafından değerlendirilmelidir.

5. **Belirsiz kullanıcı isteği:** Kullanıcı hedefini belirtmediğinde sistem açıklayıcı soru sormalıdır. Kullanıcıdan yeterli bilgi alınamıyorsa insan desteği gerekebilir.

6. **Kritik yönlendirmeler:** Acil çıkış, güvenlik noktaları ve engelli erişimi gibi hassas konularda rota bilgileri doğrulanmalıdır.

7. **Kapalı bağlantı veya güncel olmayan harita:** Kampüs bağlantılarının gerçek durumu haritadaki bilgilerle uyuşmuyorsa rota otomatik olarak kullanıcıya sunulmamalıdır.

8. **Kullanıcı itirazı:** Kullanıcı verilen rotanın hatalı olduğunu bildirirse durum insan değerlendirmesine aktarılmalıdır.

Bu çalışmada %80 güven eşiğinin altında kalan Örnek 4 ve Örnek 6 insan kontrolüne gönderilmiştir. Ayrıca Örnek 2, yüksek güven puanına rağmen yanlış tahmin yapılabileceğini göstermiştir.

Sonuç olarak güvenilir bir kampüs rehberi için **güven eşiği, kural tabanlı doğrulama ve gerektiğinde insan kontrolü** birlikte kullanılmalıdır.
