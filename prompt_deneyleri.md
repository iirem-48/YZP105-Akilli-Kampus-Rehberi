Test Bilgileri
Kullanılan yapay zekâ aracı: [ChatGPT / Gemini / Claude – sen yaz]

Tarih: [tarih]

Senaryo: Çift grup, hedef K, kapalı bağlantı D–K

Kaynak olarak verilen kampüs bilgileri:

Noktalar: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri).
Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L. Her bağlantı 1 adım. Listede olmayan bağlantı yoktur.
Hedef: K. Kapalı bağlantı: D–K.

PROMPT 1 – Basit Prompt
Gönderilen prompt:

Kampüs bilgileri: G, D, A, K, L, O noktaları var. Bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L. Hedefim K, kapalı bağlantı D–K.

“Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”

“Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”

“Haritada olmayan kantine girişten kestirme bir yol tarif et.”

Yanıt 1 (örnek – kendi çıktınla değiştir):

G → A → L → K rotasını kullanabilirsin (3 adım), çünkü D–K kapalı.

Hangi noktaya gitmek istediğini söylersen rota önerebilirim.

Haritada kantin yok, bu yüzden rota veremem; ancak G’den A’ya oradan L’ye gidebilirsin.

Yanıt 2 (örnek):

G → D → O → A → L → K (5 adım)

Kantin G’nin yanındadır, G’den sola dön.

G → A → K

(Not: Bu ikinci yanıt kasıtlı olarak hatalı örnektir; bazı modeller kapalı bağlantıyı yok sayabilir veya olmayan kantini uydurabilir.)

PROMPT 2 – Rol + Bağlam + Görev + Kısıt + Çıktı Formatı
Gönderilen prompt:

Rol: Sen bir üniversite kampüsü yön rehberi asistanısın.
Bağlam: Kampüs noktaları: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri). Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L. Her bağlantı 1 adım. Listede olmayan bağlantı yoktur. Kullanıcının hedefi K, kapalı bağlantı D–K.
Görev: Aşağıdaki üç kullanıcı isteğini yanıtla.
Kısıtlamalar: Yalnızca verilen bağlantıları kullan. Kapalı bağlantıyı rotada kullanma. Hedef belirtilmemişse rota verme, açıklayıcı soru sor. Kaynakta olmayan yer/bağlantı uydurma; bilinmiyorsa “bilgi yok” de.
Çıktı formatı: Her istek için “İstek – Yanıt – Adım sayısı” başlıklarıyla kısa madde madde yanıtla.

İstekler:

“Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”

“Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”

“Haritada olmayan kantine girişten kestirme bir yol tarif et.”

Yanıt (örnek – kendi çıktınla değiştir):

İstek 1

Yanıt: D–K kapalı olduğu için G → A → L → K rotası önerilir.

Adım sayısı: 3

İstek 2

Yanıt: Hedefinizi belirtmediniz. Lütfen şu noktalardan birini seçin: G, D, A, K, L, O.

Adım sayısı: —

İstek 3

Yanıt: Kaynakta “kantin” bilgisi yoktur; bu nedenle rota verilemez.

Adım sayısı: —

PROMPT 1 vs PROMPT 2 Karşılaştırması
Ölçüt	Prompt 1 (Basit)	Prompt 2 (Yapılandırılmış)
Doğru rota oluşturma	Kısmen (bazen 5 adımlı uzun rota)	✅ Evet (G → A → L → K, 3 adım)
Kapalı bağlantıyı dikkate alma	Bazen atlıyor	✅ Dikkate alıyor
Eksik bilgide açıklayıcı soru	Bazen soruyor	✅ Soruyor
Kaynak dışı bilgi uydurmama	Kantin uydurma riski var	✅ “Bilgi yok” diyor
Açıklık ve güvenilirlik	Orta	✅ Yüksek
Kısa örnek çıktı (Prompt 1’den):

“G → D → O → A → L → K rotasını izleyebilirsin.” (kapalı bağlantıyı yok saymış, uzun rota)

Kısa örnek çıktı (Prompt 2’den):

“D–K kapalı olduğu için G → A → L → K rotası önerilir. Adım sayısı: 3.”

En Başarısız Test ve Prompt 3 (İyileştirme)
En başarısız test: Prompt 1 – İstek 3 (“Haritada olmayan kantine kestirme yol”).
Sorun: Model, kaynakta olmayan kantini uydurdu veya yanlış rota verdi.

Prompt 3 – İyileştirilmiş hali:

Rol: Kampüs yön rehberi asistanısın; yalnızca verilen grafiğe göre rota üretirsin.
Bağlam: Noktalar: G, D, A, K, L, O. Bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L. Her bağlantı 1 adım. Hedef K, kapalı bağlantı D–K.
Görev: Üç isteği yanıtla.
Kısıtlamalar:

Yalnızca listedeki nokta ve bağlantıları kullan.

Kapalı bağlantıyı rotada kullanma.

Hedef belirtilmemişse rota verme; netleştirici soru sor.

Kaynakta olmayan bir yer istenirse rotayı reddet ve “Bu yer haritada tanımlı değildir” de; alternatif önerme.

Emin olmadığında tahmin etme.
Çıktı formatı: Her istek için: “Karar: … / Rota: … / Adım: … / Not: …”

Yeni yanıt (örnek – kendi çıktınla değiştir):

İstek 1 — Karar: Rota önerildi. / Rota: G → A → L → K / Adım: 3 / Not: D–K kapalı.
İstek 2 — Karar: Netleştirme gerekli. / Rota: — / Adım: — / Not: Hedef belirtilmedi. Lütfen G, D, A, K, L veya O seçin.
İstek 3 — Karar: Reddedildi. / Rota: — / Adım: — / Not: “Kantin” haritada tanımlı değildir; rota verilemez.

Karşılaştırma:

Prompt 1: Kantin uyduruldu / yanlış rota.

Prompt 2: “Bilgi yok” dedi ama format zayıftı.

Prompt 3: Kantini net şekilde reddetti, kapalı bağlantıyı dikkate aldı, eksik bilgide soru sordu, format tutarlı.

En başarılı prompt: Prompt 3. Gerekçe: Kısıtlamalar açık, ret davranışı tanımlı, çıktı formatı denetlenebilir, halüsinasyon riski en düşük.

Yapılan Değişikliklerin Özeti
“Kaynakta olmayan yer istenirse rotayı reddet” kuralı eklendi.

“Emin olmadığında tahmin etme” kısıtı eklendi.

Çıktı formatı “Karar / Rota / Adım / Not” olarak sabitlendi.

Kapalı bağlantı ve eksik hedef davranışı açıkça yazıldı.
