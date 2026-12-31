# YZP105 – Akıllı Kampüs Rehberi

## 1. Çalışmanın Amacı

Bu çalışmanın amacı, bir üniversite kampüsünde ziyaretçilere yol gösteren, yön tabelalarını tanıyan ve kullanıcı sorularını yanıtlayan yapay zekâ destekli bir asistanın karar verme süreçlerini incelemektir.

Çalışma kapsamında rota hesaplama, arama algoritmalarının karşılaştırılması, kural tabanlı karar verme, yapay zekâ modelinin performansını değerlendirme, prompt mühendisliği ve güvenilirlik testleri gerçekleştirilmiştir.

## 2. Öğrenci Bilgileri

- **Öğrenci numarasının son rakamı:** 0
- **Grup:** Çift
- **Hedef konum:** Kütüphane (K)
- **Kapalı bağlantı:** Danışma – Kütüphane (D–K)

## 3. Kullanılan Yapay Zekâ Aracı

- **Yapay zekâ aracı:** Claude

## 4. Depo İçeriği

| Dosya / Klasör | Açıklama |
|---|---|
| `README.md` | Çalışmanın amacı, öğrenci bilgileri, kullanılan araç ve genel sonuçlar |
| `rota_ve_kurallar.md` | Görev 1 – Kampüs grafiği, en kısa rota hesaplamaları, BFS/DFS karşılaştırması ve IF–THEN kuralları |
| `model_analizi.md` | Görev 2 – Model tahminlerinin değerlendirilmesi, Accuracy, Precision ve güven eşiği analizi |
| `prompt_deneyleri.md` | Görev 3 – Prompt 1, Prompt 2 ve Prompt 3 deneyleri, model çıktıları ve karşılaştırmalar |
| `bireysel_degerlendirme.md` | Görev 4 – Yapay zekâ ve karar verme süreçlerine ilişkin kuramsal soruların cevapları |
| `kanitlar/` | Çalışmaya ait ekran görüntüleri ve deney kanıtları (isteğe bağlı) |

## 5. Özet Sonuçlar

### Görev 1 – Rota Hesaplama ve Kurallar

- Tüm bağlantılar açıkken en kısa rota: **G → D → K (2 adım)**
- D–K bağlantısı kapalıyken alternatif en kısa rota: **G → A → L → K (3 adım)**
- Tüm bağlantıların maliyeti eşit olduğu için en kısa rotayı bulmada BFS algoritması uygundur.
- DFS algoritması her durumda en kısa rotayı garanti etmez.
- Kapalı bağlantı ve hedef konumun belirtilmemesi gibi durumlar için IF–THEN kuralları oluşturulmuştur.

### Görev 2 – Model Performans Analizi

- **Accuracy (Doğruluk):** %50
- **K sınıfı Precision (Kesinlik):** %33,3
- **Otomatik kabul güven eşiği:** %80
- **İnsan kontrolüne yönlendirilen örnekler:** Örnek 4 ve Örnek 6
- **Yüksek güvenle yapılan hatalı tahmin:** Örnek 2 (%84 güven)

Bu sonuçlar, modelin tahminlerine yalnızca güven puanına bakılarak karar verilmemesi gerektiğini göstermektedir.

### Görev 3 – Prompt Mühendisliği

Üç farklı prompt yaklaşımı denenmiş ve elde edilen çıktılar karşılaştırılmıştır.

- **Prompt 1:** Basit ve genel yönergeler kullanılmıştır.
- **Prompt 2:** Rol, bağlam, görev, kısıtlar ve çıktı formatı açıkça tanımlanmıştır.
- **Prompt 3:** Önceki deneylerde görülen eksiklikleri gidermek amacıyla açık ret kuralları ve daha belirgin çıktı formatı eklenmiştir.

**En başarılı yaklaşım: Prompt 3.**

Prompt 3; haritada bulunmayan konumlar için rota uydurmaması, kapalı bağlantıları kullanmaması ve hedef belirtilmediğinde açıklama istemesi sayesinde daha kontrollü ve güvenilir yanıtlar üretmiştir.

### Görev 4 – Bireysel Değerlendirme

Yapay zekâ sistemlerinde doğru karar verebilmek için yalnızca model tahminlerinin değil, kullanılan verilerin, kuralların, güven düzeyinin ve kullanıcıdan alınan bilgilerin de değerlendirilmesi gerektiği ele alınmıştır.

## 6. Genel Değerlendirme

Bu çalışma sonucunda, yapay zekâ destekli bir kampüs rehberinin güvenilir çalışabilmesi için rota algoritmalarının, kural tabanlı kontrollerin ve prompt tasarımının birlikte değerlendirilmesi gerektiği görülmüştür.

Ayrıca modelin yüksek güven puanıyla hatalı tahmin yapabileceği gözlemlenmiştir. Bu nedenle belirlenen güven eşiğinin altında kalan tahminlerin insan kontrolüne yönlendirilmesi ve haritada bulunmayan konumlar için sistemin tahminde bulunmak yerine açıkça bilgi vermemesi önemlidir.

Çalışmada elde edilen sonuçlar, yapay zekâ sistemlerinde doğruluk kadar güvenilirlik, açıklanabilirlik ve kontrollü karar verme süreçlerinin de önemli olduğunu göstermektedir.
