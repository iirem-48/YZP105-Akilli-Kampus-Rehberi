1. Tabela Tanıma İçin Hangi Makine Öğrenmesi Türü Kullanılabilir?
Tabela tanıma bir görüntü sınıflandırma problemidir. Bu nedenle denetimli öğrenme (supervised learning) kullanılır:

Girdi: Tabela görüntüsü (piksel verisi)

Çıktı: Sınıf etiketi (K, L, O, G, D, A gibi)

Etiketli veri seti ile model eğitilir.

Alt tür olarak derin öğrenme (deep learning) — özellikle Evrişimli Sinir Ağları (CNN) — en uygun yaklaşımdır. Alternatif olarak klasik makine öğrenmesi (SVM, Random Forest) + elle çıkarılmış özellikler de kullanılabilir, ancak doğruluk genellikle daha düşük olur.

2. CNN ve Aktarımlı Öğrenme Bu Sistemde Nasıl Kullanılabilir?
CNN (Convolutional Neural Network):

Görüntüdeki kenar, köşe, yazı, renk gibi özellikleri katman katman öğrenir.

Kampüs tabelalarının görüntüleri ile eğitilerek “K”, “L”, “O” gibi sınıfları ayırt eder.

Havuzlama katmanları sayesinde tabelanın farklı açı ve mesafelerde tanınmasını sağlar.

Aktarımlı Öğrenme (Transfer Learning):

ImageNet gibi büyük veri setlerinde önceden eğitilmiş bir model (ResNet, MobileNet, EfficientNet) alınır.

Son katman(lar) kampüs tabelası sınıflarına göre yeniden eğitilir (fine-tuning).

Avantajı: Az sayıda kampüs tabelası görüntüsüyle yüksek doğruluk elde edilir; eğitim süresi ve veri ihtiyacı azalır.

Uygulama: Ön eğitilmiş model → son katman değiştirilir → kampüs tabelalarıyla ince ayar yapılır → test edilir.

3. ELIZA (1966) ile Günümüz Büyük Dil Modelleri Arasındaki Temel Fark
Özellik	ELIZA (1966)	Günümüz LLM’leri
Çalışma prensibi	Kural tabanlı, kalıp eşleştirme (pattern matching)	Milyarlarca parametreli sinir ağları, olasılıksal dil modelleme
Anlam anlama	Yok; anahtar kelimelere göre yanıt üretir	Bağlamı ve anlamı büyük ölçüde modelleyebilir
Öğrenme	Öğrenmez, sabit kurallar	Büyük metin verisiyle ön eğitim + insan geri bildirimi (RLHF)
Esneklik	Sınırlı, konu dışına çıkamaz	Geniş konu yelpazesi, üretken
Halüsinasyon	Yok (çünkü içerik üretmez)	Olabilir (gerçek dışı bilgi üretebilir)
Bağlam	Kısa, oturum bazlı	Uzun bağlam penceresi
Özet: ELIZA kural tabanlı bir “sohbet taklidi” iken, LLM’ler dilin istatistiksel yapısını öğrenmiş üretken modellerdir; anlam çıkarımı ve genelleme yetenekleri çok daha güçlüdür, ancak güvenilirlik riskleri (halüsinasyon) de beraberinde gelir.

4. Kampüs Rehberinde Hangi Durumlarda Kural Tabanlı Sistemler Tercih Edilebilir?
Kesin ve değişmeyen bilgiler: Sabit bağlantı listesi, kapalı yollar, nokta isimleri.

Kısa rota hesabı: BFS gibi deterministik algoritmalar (LLM’e bırakmak gereksiz risk).

IF–THEN karar kuralları: “Hedef belirtilmedi” veya “bağlantı kapalı” gibi durumlar.

Güvenlik ve denetim gerektiren durumlar: Kaynak dışı bilgi verilmesinin yasak olduğu yerler.

Düşük hesaplama maliyeti: Hızlı yanıt gerektiren, internetsiz çalışması gereken sistemler.

Hibrit yaklaşım: Yönlendirme ve rota için kural tabanlı; doğal dil anlama ve serbest sorular için LLM kullanılabilir.

5. Yapay Zekânın Yanlış Yönlendirme Yapması Nasıl Önlenebilir?
Kaynak sınırlaması (RAG): Model yalnızca verilen kampüs grafiği ve belgelerden yanıt üretir.

Kısıtlı prompt: “Kaynakta olmayan bilgiyi uydurma, bilmiyorsan ‘bilgi yok’ de” talimatı.

Rota doğrulama katmanı: LLM’in önerdiği rota, kural tabanlı BFS ile kontrol edilir; uyuşmazsa reddedilir.

Kapalı bağlantı kontrolü: Üretilen rota kapalı kenar içeriyorsa otomatik düzeltme.

Düşük güven eşiği: Modelin güven skoru düşükse insan kontrolüne gönder.

Test ve denetim: Düzenli senaryo testleri (kantin örneği gibi) ile halüsinasyon kontrolü.

Şeffaflık: Yanıtın hangi kaynağa dayandığını kullanıcıya gösterme.

6. Kullanıcıların Kişisel Verilerini Korumak İçin Önlemler
Veri minimizasyonu: Yalnızca gerekli bilgiyi topla (ör. öğrenci numarası gerekiyorsa sadece son rakam).

Anonimleştirme: Konum ve sorgu geçmişini kişiye bağlanamaz hale getir.

Şifreleme: İletimde (TLS) ve depolamada şifreleme.

Erişim kontrolü: Rol bazlı yetkilendirme; loglara sadece yetkili erişir.

KVKK / GDPR uyumu: Aydınlatma metni, açık rıza, veri saklama süresi.

Oturum güvenliği: Kimlik doğrulama, oturum zaman aşımı.

Üçüncü taraf politikaları: LLM sağlayıcısına gönderilen verinin işlenme koşullarının kontrolü.

Log temizliği: Hassas verilerin loglarda tutulmaması.

7. Deneylerde Karşılaştığım En Önemli Hata
Halüsinasyon (uydurma bilgi): Basit promptta, kaynakta bulunmayan “kantin” için modelin rota tarif etmesi ve hatta “kantin G’nin yanındadır” gibi uydurma bilgi üretmesi.

Neden önemli: Kampüs rehberi gibi fiziksel yönlendirme yapan bir sistemde yanlış rota kullanıcıyı gerçekten yanlış yere götürebilir; güven kaybı yaratır.

Çözüm: Prompt 3’te “kaynakta olmayan yeri reddet” kuralı ve rota doğrulama katmanı ile bu hata büyük ölçüde giderildi.

8. Sistemin Hangi Durumlarda İnsan Kontrolüne İhtiyaç Duyacağı
Düşük güven skoru: Tabela tanıma güveni %80’in altındaysa (Örnek 4 ve Örnek 6).

Model ile kural çelişkisi: LLM’in önerdiği rota BFS sonucuyla uyuşmuyorsa.

Kaynak dışı istek: Haritada olmayan yer/bina sorulduğunda.

Belirsiz kullanıcı girdisi: Hedef belirtilmemiş veya çok kısa/anlamsız sorgu.

Kritik yönlendirme: Acil çıkış, engelli erişimi gibi hassas durumlar.

Yüksek riskli kararlar: Kapalı bağlantı + alternatif rotanın fiziksel olarak geçerli olup olmadığından emin olunamadığında.

Şikâyet / itiraz: Kullanıcı sistemin verdiği rotayı hatalı bulduğunda.

