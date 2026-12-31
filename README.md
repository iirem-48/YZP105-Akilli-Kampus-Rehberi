# YZP105 – Akıllı Kampüs Rehberi

## Çalışmanın Amacı
Bir üniversite kampüsünde ziyaretçilere yol gösteren, yön tabelalarını tanıyan ve kullanıcı sorularını yanıtlayan bir yapay zekâ asistanının karar verme süreçlerini incelemek; rota hesabı, model değerlendirmesi, prompt mühendisliği ve güvenilirlik testlerini gerçekleştirmek.

## Öğrenci Bilgileri
- **Öğrenci numarası son rakamı:** 0 (çift)
- **Grup:** Çift
- **Hedef:** Kütüphane (K)
- **Kapalı bağlantı:** D – K

## Kullanılan Yapay Zekâ Aracı
- **[Buraya kullandığın aracı yaz: ChatGPT / Gemini / Claude]**

## Depo İçeriği
| Dosya | İçerik |
|---|---|
| `README.md` | Çalışmanın amacı, grup bilgisi, kullanılan araç |
| `rota_ve_kurallar.md` | Görev 1 – Rota hesabı, BFS/DFS karşılaştırması, IF–THEN kuralları |
| `model_analizi.md` | Görev 2 – Model tahmin değerlendirmesi, Accuracy, Precision, güven eşiği |
| `prompt_deneyleri.md` | Görev 3 – Prompt 1/2/3, gerçek çıktılar, karşılaştırma |
| `bireysel_degerlendirme.md` | Görev 4 – Kuramsal soruların cevapları |
| `kanitlar/` | (İsteğe bağlı) Ekran görüntüleri |

## Özet Sonuçlar
- Tüm bağlantılar açıkken en kısa rota: **G → D → K (2 adım)**
- D–K kapalıyken alternatif en kısa rota: **G → A → L → K (3 adım)**
- Model doğruluk oranı: **%50**
- K sınıfı Precision: **≈ %33,3**
- İnsan kontrolüne giden örnekler: **Örnek 4 ve Örnek 6**
- En başarılı prompt: **Prompt 3** (rol + bağlam + görev + kısıt + çıktı formatı + ret kuralı)
