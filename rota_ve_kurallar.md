

## 1. Senaryo Bilgileri
- Öğrenci numarası: 30 → son rakam **0 (çift)**
- Grup: **Çift**
- Hedef: **Kütüphane (K)**
- Kapalı bağlantı: **D – K**

### Kampüs Grafı (Özet)
- Noktalar: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri)
- Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L
- Her bağlantının maliyeti: **1 adım**
- Listede olmayan bağlantı yoktur.

Grafın komşuluk listesi:
- G → D, A
- D → G, K, O
- A → G, L, O
- K → D, L
- L → A, K
- O → D, A

---

## 2. Tüm Bağlantılar Açıkken En Kısa Rota

Başlangıç: **G**, Hedef: **K**

### Adım adım BFS katmanları
- **0. adım (başlangıç):** {G}
- **1. adım:** G'nin komşuları → {D, A}
- **2. adım:** D'nin komşuları {G, K, O} ve A'nın komşuları {G, L, O} → yeni düğümler {K, O, L}
  - **K** bu katmanda bulundu → arama durur.

### Rota
- G → D → K

### Adım sayısı
- **2 adım**

### Neden bu rota en kısa?
- G'den K'ya doğrudan kenar yoktur (1 adım mümkün değil).
- 2 adımda ulaşmanın tek yolu G → D → K'dır; çünkü K'ya komşu düğümler D ve L'dir. G'den L'ye doğrudan kenar olmadığı için G → L → K mümkün değildir. G'den D'ye doğrudan kenar olduğu için G → D → K geçerlidir.
- Dolayısıyla **G → D → K = 2 adım** en kısa rotadır.

**Sonuç:** En kısa rota **G → D → K**, **2 adım**.

---

## 3. Kapalı Bağlantı D–K Dikkate Alındığında Alternatif En Kısa Rota

Kapalı bağlantı: **D – K**. Bu kenar grafdan çıkarılır. Güncel komşuluklar:
- G → D, A
- D → G, O
- A → G, L, O
- K → L  (D–K kapalı olduğu için K'nın tek komşusu L kalır)
- L → A, K
- O → D, A

Başlangıç: **G**, Hedef: **K**

### Adım adım BFS katmanları (D–K kapalı)
- **0. adım (başlangıç):** {G}
- **1. adım:** {D, A}
- **2. adım:** D'den {O}, A'dan {L, O} → yeni düğümler {L, O}
- **3. adım:** L'den {K}, O'dan yeni düğüm yok → **K** bulundu.

### Olası rotaların karşılaştırılması
- **G → A → L → K = 3 adım** ✅ (en kısa)
- G → D → O → A → L → K = 5 adım (daha uzun)
- G → A → O → D → ... → K'ya ulaşamaz (D–K kapalı, D'nin K'ya başka yolu yok; döngüye girer)
- G → D → O → A → G → ... → döngü, K'ya ulaşmaz

### Neden G → A → L → K en kısa?
- K'ya kapalı bağlantı nedeniyle yalnızca **L** üzerinden ulaşılabilir.
- L'ye en kısa yol: G → A → L (2 adım). G'den L'ye doğrudan kenar yoktur; A üzerinden 2 adımda ulaşılır.
- Dolayısıyla G → A → L → K = 2 + 1 = **3 adım**.
- D üzerinden gitmek D–K kapalı olduğu için K'ya ulaşmaz; O ve A üzerinden dolanmak en az 5 adım sürer.

**Sonuç:** Alternatif en kısa rota **G → A → L → K**, **3 adım**.

---

## 4. Adım Sayısı Karşılaştırması

| Durum | Rota | Adım Sayısı |
|---|---|---|
| Tüm bağlantılar açık | G → D → K | 2 |
| D–K kapalı | G → A → L → K | 3 |

### Yorum
- Kapalı bağlantı nedeniyle rota **1 adım uzamıştır** (2 → 3).
- Tüm bağlantılar açıkken kullanılan D düğümü, D–K kapandığı için K'ya ulaşmada işe yaramaz hale gelmiştir; bu nedenle rota A ve L üzerinden dolanmak zorundadır.
- Bu örnek, tek bir kenarın kapanmasının en kısa yolu nasıl değiştirdiğini ve alternatif güzergâhın neden gerekli olduğunu göstermektedir.

---

## 5. BFS ve DFS Karşılaştırması

### BFS (Breadth-First Search – Genişlik Öncelikli Arama)
- Grafı **katman katman** tarar: önce başlangıca 1 adım uzaklıktaki düğümler, sonra 2 adım, sonra 3 adım...
- Bir düğüme ilk ulaştığında, o düğüme giden yol **en kısa yoldur** (kenar maliyetleri eşitse).
- Kuyruk (queue) veri yapısı kullanır.
- Karmaşıklık: O(V + E) — düğüm ve kenar sayısına doğrusal.

### DFS (Depth-First Search – Derinlik Öncelikli Arama)
- Bir dal boyunca **sona kadar** gider, çıkmazsa geri döner (backtracking).
- İlk bulduğu yol **en kısa yol olmayabilir**; daha uzun bir rotayı erken bulabilir.
- Yığın (stack) veya özyineleme kullanır.
- Karmaşıklık: O(V + E), ancak en kısa yol garantisi yoktur.
- Döngülerde ziyaret edilen düğümler işaretlenmezse sonsuz döngü riski vardır.

### Bu Problem İçin Hangisi Daha Uygun?
**BFS daha uygundur.**

**Gerekçeler:**
1. **Tüm kenar maliyetleri 1'dir.** Bu durumda “en kısa yol” = “en az kenar sayısı” demektir. BFS, bu tanıma göre en kısa yolu **garanti eder**; DFS etmez.
2. **Hedefe en yakın katmanda ulaşmak isteriz.** BFS katman katman ilerlediği için hedefe ilk ulaştığı anda durur ve bu yol en kısadır.
3. **Küçük ve seyrek bir graf** olduğu için BFS'in bellek maliyeti sorun oluşturmaz.
4. DFS, örneğin G → D → O → A → L → K gibi 5 adımlı bir rotayı erken bulup “buldum” diyebilir; bu en kısa yol değildir.
5. Kapalı bağlantı (D–K) çıkarıldığında bile BFS, G → A → L → K'yı (3 adım) doğru şekilde bulur; DFS yine uzun bir dalı takip edebilir.

**Özet:** Eşit maliyetli, küçük ölçekli, en kısa yol istenen bu problemde **BFS tercih edilmelidir**. DFS ancak “herhangi bir yol yeterli” denseydi veya tüm rotaları listeleme gibi bir amaç olsaydı düşünülebilirdi.

---

## 6. IF–THEN Karar Kuralları

### Kural 1 – Bağlantının kapalı olması
> **IF** kullanıcının hedefe giden rotasında kapalı bir bağlantı varsa (bu senaryoda D–K)  
> **THEN** o bağlantıyı rotadan çıkar, grafı kapalı kenar olmadan yeniden hesapla ve alternatif en kısa rotayı (G → A → L → K) öner; ayrıca kullanıcıya hangi bağlantının kapalı olduğunu açıkça bildir.

### Kural 2 – Kullanıcının hedef bilgisini belirtmemesi
> **IF** kullanıcı hedefini belirtmediyse (ör. “bir yere gitmem gerekiyor”, “yol göster” gibi hedef içermeyen ifadeler)  
> **THEN** rota önerme; kullanıcıya “Hangi noktaya gitmek istiyorsunuz? Seçenekler: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri)” şeklinde açıklayıcı bir soru sor ve yanıt beklemeye geç.

*(İsteğe bağlı üçüncü kural – kaynak dışı istek:)*
> **IF** kullanıcı haritada tanımlı olmayan bir yer sorarsa (ör. “kantin”)  
> **THEN** rota vermeyi reddet ve “Bu yer kampüs haritasında tanımlı değildir” bilgisini ver; alternatif rota uydurma.

---

## 7. Kuralların Kendi Senaryomda Çalışması

### Kural 1'in çalışması
- Kullanıcı: “Girişten kütüphaneye gitmek istiyorum.”
- Sistem hedefi K olarak alır. Tüm bağlantılar açıkken rota G → D → K (2 adım) olurdu.
- Ancak D–K kapalı olduğu için Kural 1 devreye girer:
  - D–K kenarı grafdan çıkarılır.
  - BFS yeniden çalıştırılır → G → A → L → K (3 adım).
  - Kullanıcıya: “D–K bağlantısı kapalıdır. Alternatif en kısa rota: G → A → L → K (3 adım).” mesajı verilir.
- Böylece kullanıcı yanlışlıkla kapalı yola yönlendirilmez.

### Kural 2'nin çalışması
- Kullanıcı: “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”
- İfadede hedef nokta yoktur. Kural 2 devreye girer:
  - Sistem rota üretmez.
  - Kullanıcıya hedef seçenekleri listelenerek açıklayıcı soru sorulur.
  - Kullanıcı örneğin “Kütüphane” derse, o zaman Kural 1 ile birlikte G → A → L → K rotası önerilir.
- Böylece sistem rastgele bir hedef varsayıp kullanıcıyı yanlış yönlendirmez.

### Kuralların birlikte çalışması
- Kullanıcı hedef belirtmezse → Kural 2 (soru sor).
- Kullanıcı hedef belirtir ama o hedefe giden yol kapalıysa → Kural 1 (alternatif rota + kapalı bağlantı bilgisi).
- İki kural birlikte, sistemin hem eksik bilgide güvenli davranmasını hem de kapalı yollarda doğru alternatif üretmesini sağlar.
