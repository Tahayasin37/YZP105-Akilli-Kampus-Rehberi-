# Görev 1: Kampüs Rota Planlama ve Karar Kuralları

## Kampüs Grafı Tanımı
**Düğümler:**
- `G`: Giriş
- `D`: Danışma
- `A`: Asansör
- `K`: Kütüphane *(Hedef)*
- `L`: Laboratuvar
- `O`: Öğrenci İşleri

**Çift Yönlü Bağlantılar (Her biri 1 adım):**
- `G – D`
- `G – A`
- `D – K` *(Senaryo gereği kapalı)*
- `D – O`
- `A – L`
- `A – O`
- `K – L`

**Senaryo:** Çift numara grubu → **Başlangıç:** `G` (Giriş), **Hedef:** `K` (Kütüphane), **Kapalı Bağlantı:** `D – K`.

---

## 1. En Kısa Rotalar ve Adım Sayıları

### Tüm Bağlantılar Açıkken
- **Rota:** `G → D → K`
- **Adım Sayısı:** **2 adım** (`G–D` + `D–K`)

### `D – K` Bağlantısı Kapalıyken Alternatif En Kısa Rota
- **Rota:** `G → A → L → K`
- **Adım Sayısı:** **3 adım** (`G–A` + `A–L` + `L–K`)

*(Alternatif kontrol: `G → D → O → A → L → K` rotası 5 adımdır, dolayısıyla `G → A → L → K` en kısa geçerli rotadır.)*

---

## 2. BFS ve DFS Algoritmalarının Karşılaştırması

| Ölçüt | BFS (Genişlik Öncelikli Arama) | DFS (Derinlik Öncelikli Arama) |
| :--- | :--- | :--- |
| **Çalışma Mantığı** | Başlangıçtan itibaren komşuları katman katman (adım adım) tarar. | Bir dal boyunca mümkün olan en derine iner, çıkmazda geri döner. |
| **En Kısa Yol Garantisi** | Ağırlıksız (her kenarı 1 adım) graflarda **en kısa yolu garanti eder**. | En kısa yolu garanti **etmez**; uzun bir rotayı daha önce bulabilir. |
| **Kapalı Bağlantı Davranışı** | `D–K` elendiğinde 2 adımlık yol olmadığını anlayıp 3 adımlık `G→A→L→K` yolunu ilk olarak bulur. | Seçtiği komşu sırasına göre `G→D→O→A→L→K` (5 adım) yoluna sapabilir. |
| **Bellek Kullanımı** | Kuyruk (Queue) yapısı nedeniyle daha fazla bellek kullanabilir. | Yığın (Stack) yapısı nedeniyle genelde daha az bellek kullanır. |

**Bu Problem İçin Daha Uygun Algoritma:** **BFS (Breadth-First Search)**  
**Gerekçe:** Kampüsteki tüm bağlantıların maliyeti eşit (1 adım) olduğu için ziyaretçiyi en az adımda hedefe ulaştırmak gerekir. BFS, düğümleri mesafe sırasına göre ziyaret ettiğinden `K` düğümüne ulaştığı ilk anda bulunan yolun en kısa yol olduğunu matematiksel olarak garanti eder.

---

## 3. IF–THEN Karar Kuralları

### Kural 1 – Bağlantının Kapalı Olması
```text
IF (secilen_baglanti == KAPALI) THEN
    mevcut_kenari_graftan_cikar(secilen_baglanti)
    yeni_rota = BFS(baslangic, hedef, guncel_graf)
    kullaniciya_bildir("Bu yol şu anda kapalıdır. Alternatif en kısa rota: " + yeni_rota)

    IF (hedef == BILINMIYOR OR hedef == BOS) THEN
    rota_hesaplamayi_durdur()
    kullaniciya_secenekleri_sun(D, A, K, L, O)
    aciklayici_soru_sor("Hangi birime gitmek istiyorsunuz veya hangi işlemi yapacaksınız?")
