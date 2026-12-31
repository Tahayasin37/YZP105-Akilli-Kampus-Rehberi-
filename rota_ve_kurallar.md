# Görev 1: Rota Planlama, Algoritma Karşılaştırması ve Karar Kuralları

## 1. Kampüs Grafı ve Senaryo Parametreleri
- **Düğümler:** `G` (Giriş), `D` (Danışma), `A` (Asansör), `K` (Kütüphane), `L` (Laboratuvar), `O` (Öğrenci İşleri)
- **Çift Yönlü Bağlantılar (Her biri 1 adım maliyetli):** `G–D`, `G–A`, `D–K`, `D–O`, `A–L`, `A–O`, `K–L`
- **Aktif Grup Senaryosu (Çift son rakam):** Başlangıç `G`, Hedef `K`, Kapalı bağlantı `D–K`.

## 2. En Kısa Rota Hesaplamaları
### 2.1 Tüm Bağlantılar Açıkken
- **Rota:** `G → D → K`
- **Adım Sayısı:** **2 adım** (`G–D` [1] + `D–K` [1])

### 2.2 `D–K` Bağlantısı Kapalıyken Alternatif En Kısa Rota
- **Güncel Açık Kenarlar:** `G–D`, `G–A`, `D–O`, `A–L`, `A–O`, `K–L` (`D–K` çıkarılmıştır.)
- **Alternatif En Kısa Rota:** `G → A → L → K`
- **Adım Sayısı:** **3 adım** (`G–A` [1] + `A–L` [1] + `L–K` [1])
- **Diğer Geçerli Adaylar (Doğrulama):**
  - `G → D → O → A → L → K`: 5 adım (elenir)
  - `G → A → O → D → K`: `D–K` kapalı olduğu için geçersizdir.

## 3. BFS ve DFS Algoritmalarının Karşılaştırması
| Kriter | BFS (Genişlik Öncelikli Arama) | DFS (Derinlik Öncelikli Arama) |
| :--- | :--- | :--- |
| Gezinme Stratejisi | Kuyruk (FIFO) ile katman katman ilerler. | Yığın (LIFO) veya özyineleme ile dal sonuna iner. |
| En Kısa Yol Garantisi | Eşit maliyetli (1 adım) graflarda **garanti eder**. | **Garanti etmez**; komşu sırasına göre 5 adımlık yola girebilir. |
| Kapalı Bağlantı Tepkisi | `D–K` elendikten sonra 3 adımlık `G→A→L→K` yolunu ilk bulur. | Çıkmaz veya uzun dallarda gereksiz adım tüketebilir. |
| Bellek Karmaşıklığı | Geniş dallanmada daha yüksek (kuyruk boyutu). | Derin graflarda genellikle daha düşük. |

**Seçim Gerekçesi:** Kampüs bağlantıları ağırlıksız ve eşit maliyetli (1 adım) olduğundan, ziyaretçiyi en az adımda `K` noktasına ulaştırmayı matematiksel olarak garanti eden algoritma **BFS**'dir.

## 4. IF–THEN Karar Kuralları
### Kural 1: Bağlantının Kapalı Olması
```text
IF (hedef_rota_iceriyor(D-K) AND baglanti_durumu[D-K] == KAPALI) THEN
    graf_kenarlarini_guncelle(kaldir="D-K")
    alternatif_rota = BFS(baslangic="G", hedef="K", graf=guncel_graf)
    yanitla("D-K bağlantısı kapalıdır. Alternatif en kısa rota: " + alternatif_rota + " (3 adım)")

    Senaryodaki Çalışması: Normalde G→D→K (2 adım) seçilecekken kural tetiklenir, D–K devre dışı bırakılır ve sistem G→A→L→K (3 adım) önerir.

Kural 2: Kullanıcının Hedef Bilgisini Belirtmemesi
Plaintext
IF (hedef == NULL OR hedef == BELIRSIZ) THEN
    rota_hesaplamayi_durdur()
    mevcut_noktalari_sun(["D: Danışma", "A: Asansör", "K: Kütüphane", "L: Laboratuvar", "O: Öğrenci İşleri"])
    sor("Hangi noktaya gitmek istiyorsunuz ve asansör/engelsiz erişim tercihiniz var mı?")
Senaryodaki Çalışması: Varsayımsal rota üretimi engellenir; ziyaretçiye mevcut birimler sunulup netleştirme sorusu sorulur.
