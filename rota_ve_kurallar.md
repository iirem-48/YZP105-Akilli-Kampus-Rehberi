rota_ve_kurallar.md
1. Senaryo Bilgileri
Öğrenci numarası son rakamı: 0 (çift)

Grup: Çift

Hedef: Kütüphane (K)

Kapalı bağlantı: D – K

2. Tüm Bağlantılar Açıkken En Kısa Rota
Bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L

G → D → K = 2 adım

Sonuç: En kısa rota G → D → K, 2 adım.

3. Kapalı Bağlantı D–K Dikkate Alındığında Alternatif Rota
D–K kapalı olduğu için D üzerinden K’ya doğrudan geçilemez.

Olası rotalar:

G → A → L → K = 3 adım

G → A → O → D → ... (K’ya ulaşamaz, D–K kapalı)

G → D → O → A → L → K = 5 adım

Sonuç: Alternatif en kısa rota G → A → L → K, 3 adım.

4. Adım Sayısı Karşılaştırması
Durum	Rota	Adım Sayısı
Tüm bağlantılar açık	G → D → K	2
D–K kapalı	G → A → L → K	3
Kapalı bağlantı nedeniyle rota 1 adım uzamıştır.

5. BFS ve DFS Karşılaştırması
BFS (Breadth-First Search): Grafı katman katman tarar. Tüm bağlantılar eşit maliyetli (1 adım) olduğu için en kısa yolu garanti eder. Bu problem için daha uygundur.

DFS (Depth-First Search): Bir dal boyunca sona kadar gider, geri döner. En kısa yolu garanti etmez; daha uzun bir rota bulabilir. Ayrıca döngülerde dikkatli olunması gerekir.

Gerekçe: Tüm kenar maliyetleri 1 olduğundan en kısa rota = en az kenar sayısı. BFS bunu garanti eder, DFS etmez. Bu yüzden BFS tercih edilmelidir.

6. IF–THEN Karar Kuralları
Kural 1 – Bağlantının kapalı olması:

IF kullanıcının hedefe giden rotasında kapalı bir bağlantı varsa (örneğin D–K)
THEN o bağlantıyı rotadan çıkar ve alternatif en kısa rotayı (G → A → L → K) öner; kullanıcıya bağlantının kapalı olduğunu bildir.

Kural 2 – Kullanıcının hedef bilgisini belirtmemesi:

IF kullanıcı hedefini belirtmediyse
THEN rota önerme; kullanıcıya “Hangi noktaya gitmek istiyorsunuz? (G, D, A, K, L, O)” şeklinde açıklayıcı soru sor.

7. Kuralların Senaryoda Çalışması
Kural 1: Kullanıcı “Girişten kütüphaneye gitmek istiyorum” derse, sistem D–K kapalı olduğu için doğrudan G → D → K rotasını veremez. Kural devreye girer ve G → A → L → K (3 adım) rotasını önerir; ayrıca “D–K bağlantısı kapalıdır” bilgisini ekler.

Kural 2: Kullanıcı “Bir yere gitmem gerekiyor” gibi hedef belirtmeyen bir istek yazarsa, sistem rota üretmez; hedef noktasını sormak için açıklayıcı soru sorar.
