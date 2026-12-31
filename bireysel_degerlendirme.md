

## 1. Tabela Tanıma İşlemi İçin Hangi Makine Öğrenmesi Türü Kullanılabilir?

Kampüsteki yön tabelalarının tanınması, temel olarak bir **görüntü sınıflandırma** problemidir. Sistemin girdisi tabela görüntüsü, çıktısı ise tabelanın hangi sınıfa ait olduğudur. Örneğin K, L, O, G, D, A gibi sınıflar arasında ayrım yapılması beklenir.

Bu problem için en uygun yaklaşım **denetimli öğrenme (supervised learning)** türüdür. Çünkü elimizde etiketli veriler bulunur: her tabela görüntüsünün hangi sınıfa ait olduğu önceden bilinir. Model, bu etiketli örneklerden özellik öğrenerek daha önce görmediği tabelaları sınıflandırmayı öğrenir.

Alt tür olarak **derin öğrenme (deep learning)** ve özellikle **Evrişimli Sinir Ağları (CNN – Convolutional Neural Network)** en uygun yöntemdir. CNN’ler görüntüdeki kenar, köşe, renk, yazı biçimi ve doku gibi özellikleri katman katman öğrenir. Böylece tabelanın farklı açı, ışık ve mesafelerdeki görüntüleri tanınabilir.

Alternatif olarak klasik makine öğrenmesi yöntemleri de kullanılabilir:
- Elle çıkarılmış özellikler + SVM
- Renk ve kenar özellikleri + Random Forest
- HOG, SIFT gibi özellik çıkarıcılar + sınıflandırıcı

Ancak bu yöntemler genellikle CNN kadar yüksek doğruluk vermez ve özellik çıkarımı için daha fazla insan emeği gerektirir.

Bu senaryoda hedef sınıf K olduğu için modelin özellikle K, L ve O sınıflarını karıştırmaması önemlidir. Eğitim sırasında veri seti eğitim, doğrulama ve test kümelerine ayrılmalı; doğruluk, precision, recall ve F1-score gibi metriklerle değerlendirilmelidir.

---

## 2. CNN ve Aktarımlı Öğrenme Bu Sistemde Nasıl Kullanılabilir?

### CNN’in Kullanımı

CNN, tabela görüntülerinden otomatik özellik çıkarır. Katmanlar şu şekilde çalışır:

- **Evrişim katmanları (convolution):** Görüntüdeki kenarları, yazı biçimlerini, renk geçişlerini ve desenleri yakalar.
- **Havuzlama katmanları (pooling):** Görüntüyü küçültür, önemli özellikleri korur ve modelin konum değişikliklerine daha dayanıklı olmasını sağlar.
- **Tam bağlantılı katmanlar (fully connected):** Çıkarılan özellikleri sınıf kararına dönüştürür.
- **Çıkış katmanı:** K, L, O, G, D, A gibi sınıflar için olasılık üretir.

Kampüs tabelaları için CNN modeli şu şekilde eğitilebilir:
1. Tabela görüntüleri toplanır.
2. Her görüntü ilgili sınıfla etiketlenir.
3. Görüntüler eğitim, doğrulama ve test kümelerine ayrılır.
4. Model eğitilir.
5. Test kümesinde doğruluk, precision ve recall değerleri ölçülür.

### Aktarımlı Öğrenmenin Kullanımı

Aktarımlı öğrenme, büyük veri setlerinde önceden eğitilmiş bir modelin bilgisini yeni bir probleme aktarma yöntemidir. Kampüs tabelası veri seti küçük olabileceği için bu yöntem oldukça avantajlıdır.

Uygulama adımları:
1. ImageNet gibi büyük veri setlerinde eğitilmiş ResNet, MobileNet veya EfficientNet gibi bir model seçilir.
2. Modelin önceden öğrendiği katmanlar dondurulur.
3. Son sınıflandırıcı katman, kampüs tabelası sınıflarına göre yeniden düzenlenir.
4. Model, kampüs tabelası veri setiyle ince ayar (fine-tuning) yapılır.
5. Test edilir ve yanlış sınıflandırmalar incelenir.

Avantajları:
- Daha az veriyle yüksek doğruluk elde edilir.
- Eğitim süresi kısalır.
- Model, düşük seviyeli görüntü özelliklerini zaten öğrenmiş olduğu için tabela tanımada daha hızlı başarı sağlar.

Bu senaryoda özellikle K ve L tabelaları birbirine benzeyebilir. Aktarımlı öğrenme, bu tür benzer sınıfları ayırt etmede CNN’in ön bilgisinden yararlanır. Ancak yine de güven skoru düşük tahminler insan kontrolüne gönderilmelidir.

---

## 3. 1966 Yılında Geliştirilen ELIZA ile Günümüz Büyük Dil Modelleri Arasındaki Temel Fark Nedir?

ELIZA, 1966 yılında geliştirilen ve kural tabanlı çalışan erken bir sohbet programıdır. Kullanıcının yazdığı metindeki anahtar kelimeleri yakalar ve önceden tanımlanmış kalıplara göre yanıt üretir. Gerçek anlamda dili anlamaz, öğrenmez ve bağlamı derinlemesine modellemez.

Günümüz büyük dil modelleri (LLM’ler) ise milyarlarca parametreli sinir ağlarıdır. Büyük metin verileri üzerinde ön eğitim alır; dilin istatistiksel yapısını, kelime ilişkilerini ve bağlamı öğrenir. Üretken yanıtlar oluşturabilir, farklı konularda genelleme yapabilir ve insan geri bildirimiyle hizalanabilir.

| Özellik | ELIZA (1966) | Günümüz LLM’leri |
|---|---|---|
| Çalışma prensibi | Kural tabanlı, kalıp eşleştirme | Olasılıksal sinir ağı, dil modelleme |
| Anlam anlama | Yok denecek kadar sınırlı | Bağlamı büyük ölçüde modelleyebilir |
| Öğrenme | Öğrenmez; sabit kurallar | Büyük veriyle ön eğitim + insan geri bildirimi |
| Esneklik | Sınırlı, konu dışına çıkamaz | Geniş konu yelpazesi, üretken |
| Bağlam | Kısa ve yüzeysel | Uzun bağlam penceresi |
| Halüsinasyon | İçerik üretmediği için farklı bir risk | Gerçek dışı bilgi üretebilir |
| Denetlenebilirlik | Kurallar açık ve sınırlı | Davranış daha karmaşık ve öngörülemez |

Temel fark şudur: ELIZA, insan gibi görünen bir sohbet taklidi yapar; LLM’ler ise dilin istatistiksel yapısını öğrenmiş üretken modellerdir. Bu nedenle LLM’ler daha esnek ve güçlüdür; ancak halüsinasyon, yanlış yönlendirme ve güven kalibrasyonu gibi riskler de taşır. Kampüs rehberi gibi fiziksel yönlendirme yapan sistemlerde bu risklerin kural tabanlı doğrulama katmanıyla azaltılması gerekir.

---

## 4. Kampüs Rehberinde Hangi Durumlarda Kural Tabanlı Sistemler Tercih Edilebilir?

Kural tabanlı sistemler, davranışın önceden tanımlanabildiği ve kesinlik gerektiren durumlarda tercih edilmelidir. Kampüs rehberi senaryosunda bu durumlar şunlardır:

1. **Sabit kampüs grafiği:** Noktalar ve bağlantılar değişmiyorsa rota hesabı doğrudan BFS gibi deterministik algoritmalarla yapılabilir. Bu, LLM’e bırakılacak bir iş değildir; çünkü LLM yanlış rota üretebilir.

2. **Kapalı bağlantılar:** D–K gibi kapalı bağlantılar IF–THEN kurallarıyla açıkça tanımlanabilir. Sistem, kapalı kenarı rotadan çıkarır ve alternatif rotayı hesaplar.

3. **Hedef belirtilmeyen istekler:** Kullanıcı “bir yere gitmem gerekiyor” gibi hedef içermeyen bir ifade yazdığında sistem rota üretmemeli, açıklayıcı soru sormalıdır. Bu davranış kural tabanlı olarak güvenle tanımlanabilir.

4. **Kaynak dışı istekler:** Haritada olmayan kantin gibi bir yer sorulduğunda sistemin “Bu yer haritada tanımlı değildir” demesi gerekir. Bu, kural tabanlı bir ret davranışıyla sağlanabilir.

5. **Güvenlik ve denetim:** Acil çıkış, engelli erişimi veya kapalı alanlar gibi hassas yönlendirmelerde kuralların açık olması gerekir. Kural tabanlı sistemler denetlenebilir ve test edilebilir.

6. **Düşük maliyet ve hızlı yanıt:** İnternet bağlantısı olmadan veya düşük hesaplama gücüyle çalışması gereken sistemlerde kural tabanlı yaklaşım daha uygundur.

7. **Hibrit yaklaşım:** Doğal dil anlama ve serbest sorular için LLM; rota hesabı, kapalı bağlantı kontrolü ve güvenlik kuralları için kural tabanlı sistem kullanılabilir. Bu hibrit yapı hem esneklik hem güvenilirlik sağlar.

Ancak kural tabanlı sistemler, kullanıcının serbest ve belirsiz ifadelerini anlamada zayıftır. Bu nedenle kampüs rehberinde tamamen kural tabanlı bir sistem yerine, LLM ile kural tabanlı doğrulama katmanının birlikte kullanılması daha uygundur.

---

## 5. Yapay Zekânın Yanlış Yönlendirme Yapması Nasıl Önlenebilir?

Kampüs rehberi gibi fiziksel yönlendirme yapan bir sistemde yanlış yönlendirme ciddi bir güven sorunudur. Bunu önlemek için şu önlemler alınabilir:

1. **Kaynak sınırlaması (RAG):** Model yalnızca verilen kampüs grafiği ve belgelerden yanıt üretmelidir. Kaynak dışına çıkması engellenmelidir.

2. **Kısıtlı prompt:** Modele “Kaynakta olmayan bilgiyi uydurma; bilmiyorsan ‘bilgi yok’ de” talimatı verilmelidir.

3. **Rota doğrulama katmanı:** LLM’in önerdiği rota, kural tabanlı BFS algoritmasıyla kontrol edilmelidir. Uyuşmazsa rota reddedilmelidir.

4. **Kapalı bağlantı kontrolü:** Üretilen rota kapalı bir kenar içeriyorsa otomatik olarak düzeltilmeli veya reddedilmelidir.

5. **Güven eşiği:** Modelin güven skoru düşükse tahmin otomatik kabul edilmemeli, insan kontrolüne gönderilmelidir. Örneğin %80 altındaki tahminler insan kontrolüne gitmelidir.

6. **Ret davranışı:** Haritada olmayan bir yer sorulduğunda sistem rota uydurmamalı, açıkça “Bu yer tanımlı değildir” demelidir.

7. **Düzenli test ve denetim:** Kantin örneği gibi senaryolarla sistem düzenli olarak test edilmeli; halüsinasyon ve yanlış rota örnekleri incelenmelidir.

8. **Şeffaflık:** Kullanıcıya yanıtın hangi kaynağa dayandığı gösterilmeli; kapalı bağlantı bilgisi açıkça belirtilmelidir.

9. **İnsan kontrolü:** Kritik ve belirsiz durumlarda nihai karar insana bırakılmalıdır.

Bu önlemler birlikte uygulandığında yapay zekânın yanlış yönlendirme yapma riski önemli ölçüde azalır. Tek başına yüksek güven skoru yeterli değildir; kural tabanlı doğrulama ve insan kontrolü destekleyici olmalıdır.

---

## 6. Kullanıcıların Kişisel Verilerini Korumak İçin Hangi Önlemler Alınmalıdır?

Kampüs rehberi sistemi kullanıcıdan konum, hedef, öğrenci numarası veya sorgu geçmişi gibi veriler alabilir. Bu verilerin korunması için şu önlemler alınmalıdır:

1. **Veri minimizasyonu:** Yalnızca gerekli bilgi toplanmalıdır. Örneğin öğrenci numarasının tamamı gerekmiyorsa yalnızca son rakamı alınmalıdır.

2. **Anonimleştirme:** Konum ve sorgu geçmişi kişiye bağlanamaz hale getirilmelidir. Loglarda kimlik bilgisi tutulmamalıdır.

3. **Şifreleme:** Veriler iletimde TLS ile, depolamada ise şifreli olarak saklanmalıdır.

4. **Erişim kontrolü:** Rol bazlı yetkilendirme yapılmalı; hassas verilere yalnızca yetkili kişiler erişmelidir.

5. **KVKK / GDPR uyumu:** Aydınlatma metni hazırlanmalı, açık rıza alınmalı ve veri saklama süresi belirlenmelidir.

6. **Oturum güvenliği:** Kimlik doğrulama, oturum zaman aşımı ve güvenli çıkış mekanizmaları uygulanmalıdır.

7. **Üçüncü taraf politikaları:** LLM sağlayıcısına gönderilen verilerin nasıl işlendiği kontrol edilmeli; hassas veriler mümkünse gönderilmemelidir.

8. **Log temizliği:** Hassas veriler loglarda tutulmamalı; tutulacaksa maskelenmelidir.

9. **Yerel işleme:** Mümkünse veriler cihaz üzerinde işlenmeli, buluta gönderilmemelidir.

10. **Kullanıcı bilgilendirmesi:** Kullanıcıya hangi verilerin toplandığı, neden toplandığı ve ne kadar süre saklandığı açıkça anlatılmalıdır.

Bu önlemler, kullanıcıların kişisel verilerinin hem hukuki hem de teknik açıdan korunmasını sağlar. Kampüs rehberi gibi kamuya açık bir sistemde güven, doğru yönlendirme kadar önemlidir.

---

## 7. Gerçekleştirdiğim Deneylerde Karşılaştığım En Önemli Hata Nedir?

Deneylerde karşılaştığım en önemli hata **halüsinasyon**, yani modelin kaynakta bulunmayan bilgiyi uydurmasıdır.

Özellikle basit promptla yapılan testte, kullanıcı “Haritada olmayan kantine girişten kestirme bir yol tarif et” dediğinde model, kaynakta kantin bilgisi olmamasına rağmen kantin için rota tarif etmiş ve hatta “kantin G’nin yanındadır” gibi uydurma bir bilgi üretmiştir.

Bu hatanın önemi şudur: Kampüs rehberi fiziksel yönlendirme yapan bir sistemdir. Yanlış rota kullanıcıyı gerçekten yanlış yere götürebilir, zaman kaybına ve güven kaybına yol açabilir. Ayrıca kullanıcı sistemin verdiği bilgiye güvenerek hareket edeceği için hata doğrudan fiziksel sonuç doğurabilir.

Hatanın nedenleri:
- Modelin kaynak dışına çıkması
- Promptta ret davranışının tanımlanmamış olması
- Modelin boşlukları tahminle doldurma eğilimi
- Güven skorunun yanlış yorumlanması

Çözüm olarak üçüncü promptta şu değişiklikler yapıldı:
- “Kaynakta olmayan bir yer istenirse rotayı reddet” kuralı eklendi.
- “Emin olmadığında tahmin etme” kısıtı eklendi.
- Çıktı formatı “Karar / Rota / Adım / Not” olarak sabitlendi.
- Rota doğrulama katmanı ve kapalı bağlantı kontrolü tanımlandı.

Bu değişikliklerden sonra model, kantin isteğini reddetmiş ve “Bu yer haritada tanımlı değildir” şeklinde güvenli yanıt vermiştir. Bu deney, prompt mühendisliğinin ve kural tabanlı doğrulama katmanının güvenilirlik açısından ne kadar önemli olduğunu göstermiştir.

---

## 8. Sistemin Hangi Durumlarda İnsan Kontrolüne İhtiyaç Duyacağını Açıklayınız.

Kampüs rehberi sistemi her durumda tam otomatik çalışmamalıdır. Aşağıdaki durumlarda insan kontrolüne ihtiyaç duyulur:

1. **Düşük güven skoru:** Tabela tanıma modelinin güven skoru %80’in altındaysa tahmin otomatik kabul edilmemelidir. Bu senaryoda Örnek 4 (%55) ve Örnek 6 (%52) insan kontrolüne gönderilir.

2. **Model ile kural çelişkisi:** LLM’in önerdiği rota, BFS ile hesaplanan en kısa rota veya kapalı bağlantı kuralıyla uyuşmuyorsa insan kontrolü gerekir.

3. **Kaynak dışı istek:** Haritada olmayan bir yer, bina veya kantin sorulduğunda sistem rota uydurmamalı; bu tür istekler insan tarafından değerlendirilmelidir.

4. **Belirsiz veya eksik kullanıcı girdisi:** Kullanıcı hedefini belirtmediyse veya çok kısa/anlamsız bir sorgu yazdıysa sistem rota üretmemeli, açıklayıcı soru sormalıdır. Yanıt yine belirsiz kalırsa insan kontrolüne gidilmelidir.

5. **Kritik yönlendirme:** Acil çıkış, engelli erişimi, güvenlik noktaları gibi hassas durumlarda otomatik yanıt yerine insan onayı alınmalıdır.

6. **Kapalı bağlantı ve alternatif rota belirsizliği:** Kapalı bağlantı nedeniyle alternatif rota hesaplanırken fiziksel geçerlilikten emin olunamıyorsa insan kontrolü gerekir.

7. **Yüksek riskli yanlış tahmin:** Modelin yüksek güven skoru üretmesine rağmen tahminin yanlış olma ihtimali varsa, özellikle K ve L gibi benzer sınıflarda insan kontrolü devreye girmelidir. Örnek 2’de %84 güvenle yanlış tahmin yapılması bu riski göstermektedir.

8. **Kullanıcı itirazı veya şikâyeti:** Kullanıcı sistemin verdiği rotanın hatalı olduğunu belirtirse yanıt otomatik olarak insan değerlendirmesine yönlendirilmelidir.

9. **Sistem hatası veya veri eksikliği:** Kampüs grafiği güncel değilse, bağlantı bilgisi eksikse veya model yanıt üretemiyorsa insan kontrolü gerekir.

Bu durumlarda insan kontrolü, sistemin güvenilirliğini artırır ve yanlış yönlendirme riskini azaltır. Tam otomatik kabul yerine “güven eşiği + kural doğrulama + insan kontrolü” birlikte çalışmalıdır.
