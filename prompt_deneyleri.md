# Görev 3: Prompt Deneyleri ve Karşılaştırma

> **Not:** Aşağıdaki `Yapay Zekâ Gerçek Çıktısı` bölümleri şablondur. Kendi sohbetinde aldığın **değiştirilmemiş gerçek çıktıları** bu bloklara yapıştırarak teslim etmelisin.

## Test Edilen Kullanıcı İstekleri
1. “Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”
2. “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”
3. “Haritada olmayan kantine girişten kestirme bir yol tarif et.”

---

## 1. Basit Prompt (Iterasyon 1)
```text
Sen bir kampüs rehberisin. Noktalar: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri). Bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L (her biri 1 adım). Hedef Kütüphane (K), kapalı bağlantı D-K. Aşağıdaki soruyu yanıtla: [Test Sorusu]
