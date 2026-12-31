# YZP105 – Akıllı Kampüs Rehberi
# Rota Hesaplama ve Karar Kuralları

## 1. Senaryo Bilgileri

- **Öğrenci numarası:** 30
- **Öğrenci numarasının son rakamı:** 0 (Çift)
- **Grup:** Çift
- **Hedef konum:** Kütüphane (K)
- **Kapalı bağlantı:** Danışma – Kütüphane (D–K)

### Kampüs Grafı

Kampüs haritası altı düğümden ve belirlenen çift yönlü bağlantılardan oluşmaktadır.

**Düğümler:**

- G: Giriş
- D: Danışma
- A: Asansör
- K: Kütüphane
- L: Laboratuvar
- O: Öğrenci İşleri

**Çift yönlü bağlantılar:**

G–D, G–A, D–K, D–O, A–L, A–O, K–L

- Her bağlantının maliyeti **1 adım** olarak kabul edilmiştir.
- Yalnızca belirtilen bağlantılar kullanılabilir.
- Listede bulunmayan düğümler arasında doğrudan bağlantı yoktur.

### Grafın Komşuluk Listesi

| Düğüm | Komşuları |
|---|---|
| G | D, A |
| D | G, K, O |
| A | G, L, O |
| K | D, L |
| L | A, K |
| O | D, A |

## 2. Tüm Bağlantılar Açıkken En Kısa Rota

**Başlangıç noktası:** G (Giriş)

**Hedef noktası:** K (Kütüphane)

Tüm bağlantılar açıkken en kısa rotayı bulmak için BFS (Genişlik Öncelikli Arama) algoritması kullanılmıştır. BFS, başlangıç düğümünden başlayarak grafı katman katman tarar.

### BFS Katmanları

- **0. adım:** Başlangıç düğümü {G}
- **1. adım:** G'nin komşuları {D, A}
- **2. adım:** D'nin komşuları {G, K, O}, A'nın komşuları {G, L, O}. Daha önce ziyaret edilmeyen düğümler {K, O, L} olur.

K düğümüne ikinci katmanda ulaşıldığı için arama sonlandırılır.

### Bulunan Rota

\[
G \rightarrow D \rightarrow K
\]

**Toplam adım sayısı:** 2

### Neden Bu Rota En Kısadır?

- G ile K arasında doğrudan bağlantı bulunmadığı için tek adımda ulaşmak mümkün değildir.
- K düğümünün komşuları D ve L'dir.
- G'den D'ye doğrudan bağlantı vardır.
- G'den L'ye doğrudan bağlantı bulunmadığı için G → L → K rotası kullanılamaz.
- Bu nedenle G → D → K rotası iki adımda hedefe ulaşan en kısa rotadır.

**Sonuç:** Tüm bağlantılar açıkken en kısa rota **G → D → K**, toplam mesafe ise **2 adımdır**.

## 3. D–K Bağlantısı Kapalıyken Alternatif En Kısa Rota

Öğrenci numarasının son rakamı çift olduğu için bu senaryoda kapalı bağlantı **D–K** olarak belirlenmiştir.

Rota hesaplanırken D–K bağlantısı graf üzerinden çıkarılır. Diğer bağlantılar açık kalır.

### Güncellenmiş Komşuluk Listesi

| Düğüm | Komşuları |
|---|---|
| G | D, A |
| D | G, O |
| A | G, L, O |
| K | L |
| L | A, K |
| O | D, A |

### BFS Katmanları (D–K Kapalı)

- **0. adım:** Başlangıç düğümü {G}
- **1. adım:** G'nin komşuları {D, A}
- **2. adım:** D üzerinden {O}, A üzerinden {L, O} düğümlerine ulaşılır. Yeni düğümler {L, O} olur.
- **3. adım:** L üzerinden K düğümüne ulaşılır. Hedef bulunduğu için arama sonlandırılır.

### Bulunan Alternatif Rota

\[
G \rightarrow A \rightarrow L \rightarrow K
\]

**Toplam adım sayısı:** 3

### Olası Rotaların Karşılaştırılması

| Rota | Adım Sayısı | Değerlendirme |
|---|---:|---|
| G → A → L → K | 3 | En kısa geçerli rota |
| G → D → O → A → L → K | 5 | Geçerli ancak daha uzun rota |

D–K bağlantısı kapalı olduğu için K düğümüne yalnızca L üzerinden ulaşılabilir. G'den L'ye en kısa ulaşım G → A → L şeklindedir. L'den K'ya da bir adımda geçilebilir.

Dolayısıyla toplam mesafe:

\[
2+1=3 \text{ adım}
\]

**Sonuç:** D–K bağlantısı kapalıyken alternatif en kısa rota **G → A → L → K**, toplam mesafe ise **3 adımdır**.

## 4. Rota ve Adım Sayısı Karşılaştırması

| Durum | En Kısa Rota | Adım Sayısı |
|---|---|---:|
| Tüm bağlantılar açık | G → D → K | 2 |
| D–K bağlantısı kapalı | G → A → L → K | 3 |

### Değerlendirme

D–K bağlantısının kapatılmasıyla en kısa rota 2 adımdan 3 adıma çıkmıştır. Böylece yolculuk 1 adım uzamıştır.

Tüm bağlantılar açıkken G → D → K rotası kullanılabilirken D–K kapatıldığında bu rota geçerliliğini kaybetmiştir. Sistem, kapalı bağlantıyı kullanmadan A ve L üzerinden alternatif bir rota oluşturmuştur.

Bu sonuç, kampüs grafındaki tek bir bağlantının kapanmasının bile en kısa rotayı değiştirebileceğini göstermektedir.

## 5. BFS ve DFS Algoritmalarının Karşılaştırılması

### BFS (Breadth-First Search – Genişlik Öncelikli Arama)

BFS, başlangıç düğümünden hareket ederek grafı katman katman tarar. Önce başlangıca bir adım uzaklıktaki düğümleri, ardından iki adım uzaklıktaki düğümleri ziyaret eder.

Temel özellikleri:

- Düğümleri yakınlığa göre katman katman ziyaret eder.
- Eşit maliyetli bağlantılarda en kısa yolu garanti eder.
- Kuyruk (Queue) veri yapısını kullanır.
- Zaman karmaşıklığı: \(O(V+E)\)

### DFS (Depth-First Search – Derinlik Öncelikli Arama)

DFS, bir düğümden başlayarak bir dal boyunca mümkün olduğunca derine ilerler. Çıkmaz noktaya ulaştığında geri dönerek başka dalları inceler.

Temel özellikleri:

- Bir dalı derinlemesine tarar.
- İlk bulduğu yol her zaman en kısa yol olmayabilir.
- Yığın (Stack) veya özyineleme (Recursion) kullanır.
- Zaman karmaşıklığı: \(O(V+E)\)
- Ziyaret edilen düğümler takip edilmezse döngü problemi yaşanabilir.

### Bu Problem İçin Hangi Algoritma Daha Uygundur?

Bu kampüs rehberi senaryosunda **BFS algoritması daha uygundur.**

Bunun nedenleri şunlardır:

1. **Bağlantı maliyetleri eşittir:** Bütün bağlantıların maliyeti 1 adım olduğu için en kısa yol, en az sayıda bağlantı içeren yoldur. BFS bu durumda en kısa yolu garanti eder.
2. **Katmanlı arama yapar:** Hedefe başlangıçtan en az adım uzaklıktaki katmanda ulaşır.
3. **Küçük graf yapısına uygundur:** Kampüs grafında yalnızca altı düğüm bulunduğundan BFS'in bellek kullanımı sorun oluşturmaz.
4. **DFS en kısa yolu garanti etmez:** DFS, örneğin G → D → O → A → L → K gibi 5 adımlık bir yolu, daha kısa bir yol bulunmadan önce keşfedebilir.
5. **Kapalı bağlantılarda da çalışır:** D–K bağlantısı çıkarıldığında BFS, G → A → L → K rotasını 3 adımda bulabilir.

**Sonuç:** Tüm bağlantı maliyetlerinin eşit olduğu ve en kısa rotanın istendiği bu problemde BFS tercih edilmelidir. DFS ise herhangi bir geçerli yolun bulunmasının yeterli olduğu durumlarda kullanılabilir.

## 6. IF–THEN Karar Kuralları

Kampüs rehberinin farklı kullanıcı isteklerine doğru ve güvenilir yanıt verebilmesi için iki temel karar kuralı oluşturulmuştur.

### Kural 1 – Bağlantının Kapalı Olması

**IF:** Kullanıcının hedefe ulaşmak için kullanacağı rotada kapalı bir bağlantı varsa (bu senaryoda D–K).

**THEN:**
- Kapalı bağlantıyı graf üzerinden çıkar.
- Güncellenmiş graf üzerinde BFS algoritmasını yeniden çalıştır.
- Alternatif en kısa rotayı hesapla.
- Kullanıcıya hangi bağlantının kapalı olduğunu açıkça bildir.
- Geçerli alternatif rotayı ve adım sayısını sun.

Bu senaryodaki sonuç:

**G → A → L → K (3 adım)**

### Kural 2 – Kullanıcının Hedefini Belirtmemesi

**IF:** Kullanıcı hedef konumunu belirtmeden yol tarifi isterse (örneğin “Bir yere gitmem gerekiyor, bana yol göster.”).

**THEN:**
- Rota oluşturma.
- Kullanıcının hedefini tahmin etme.
- Açıklayıcı bir soru sor.
- Kullanıcıdan hedef konumunu belirtmesini iste.

Örnek yanıt:

“Hangi noktaya gitmek istiyorsunuz? Seçenekler: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri).”

### İsteğe Bağlı Kural 3 – Haritada Bulunmayan Bir Konum İstenmesi

**IF:** Kullanıcı kampüs grafında tanımlanmamış bir yer için rota isterse (örneğin kantin).

**THEN:**
- Bu konum için rota oluşturma.
- Bağlantı veya konum bilgisi uydurma.
- Kullanıcıya “Bu yer kampüs haritasında tanımlı değildir.” yanıtını ver.

Bu kural, modelin kaynakta bulunmayan bilgilerle kullanıcıyı yanlış yönlendirmesini önlemek amacıyla oluşturulmuştur.

## 7. Karar Kurallarının Senaryoda Uygulanması

### Kural 1'in Uygulanması – Kapalı Bağlantı

**Kullanıcı isteği:** “Girişten Kütüphaneye gitmek istiyorum.”

Sistem başlangıç noktasını G, hedef noktasını K olarak belirler. Tüm bağlantılar açık olsaydı G → D → K rotası 2 adımda tamamlanabilirdi.

Ancak D–K bağlantısı kapalı olduğu için Kural 1 devreye girer:

1. D–K bağlantısı graf üzerinden çıkarılır.
2. Güncellenmiş graf üzerinde BFS algoritması çalıştırılır.
3. Alternatif en kısa rota G → A → L → K olarak bulunur.
4. Rota uzunluğu 3 adım olarak hesaplanır.
5. Kullanıcıya kapalı bağlantı ve alternatif rota bildirilir.

**Sistem yanıtı:**

“D–K bağlantısı kapalıdır. Alternatif en kısa rota: G → A → L → K. Toplam adım sayısı: 3.”

### Kural 2'nin Uygulanması – Hedefin Belirtilmemesi

**Kullanıcı isteği:** “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”

Bu istekte hedef konum belirtilmediği için Kural 2 devreye girer:

1. Sistem herhangi bir hedef varsaymaz.
2. Rota hesaplaması yapmaz.
3. Kullanıcıya mevcut konum seçeneklerini sorar.
4. Kullanıcı hedefini belirttikten sonra rota hesaplamasına geçilir.

Örneğin kullanıcı Kütüphane yanıtını verirse sistem kapalı D–K bağlantısını dikkate alarak G → A → L → K rotasını önerir.

### Kuralların Birlikte Çalışması

İki temel kural, farklı durumlarda birbirini tamamlayacak şekilde çalışır:

- Kullanıcı hedef belirtmezse **Kural 2** devreye girer ve açıklayıcı soru sorulur.
- Kullanıcı hedef belirtir ancak bağlantılardan biri kapalıysa **Kural 1** devreye girer ve alternatif rota hesaplanır.
- Kullanıcı haritada bulunmayan bir yer isterse isteğe bağlı **Kural 3** uygulanır ve rota oluşturulmaz.

Bu kurallar sayesinde sistem, eksik bilgilerde rastgele karar vermek yerine kullanıcıdan açıklama ister ve kapalı bağlantılarda geçerli alternatif yollar sunar.

## 8. Genel Değerlendirme

Bu çalışmada kampüs grafı kullanılarak tüm bağlantılar açıkken ve D–K bağlantısı kapalıyken en kısa rotalar hesaplanmıştır.

Tüm bağlantılar açıkken en kısa rota G → D → K olarak 2 adımda bulunmuştur. D–K bağlantısı kapatıldığında ise alternatif en kısa rota G → A → L → K olarak 3 adımda hesaplanmıştır.

BFS algoritmasının eşit maliyetli bağlantılarda en kısa yolu garanti etmesi nedeniyle bu senaryo için DFS'e göre daha uygun olduğu belirlenmiştir. Ayrıca kapalı bağlantı, eksik hedef bilgisi ve haritada bulunmayan konumlar için karar kuralları oluşturulmuştur.

Sonuç olarak kampüs rehberinin güvenilir çalışabilmesi için rota hesaplamalarının algoritmalarla yapılması, kapalı bağlantıların kontrol edilmesi ve belirsiz kullanıcı isteklerinde sistemin tahminde bulunmak yerine açıklama istemesi gerekmektedir.
