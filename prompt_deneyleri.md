# Görev 3: Prompt Deneyleri, Simüle Edilmiş Çıktılar ve Karşılaştırma

> Not: Aşağıdaki yanıtlar, çift numara senaryosu (Başlangıç: `G`, Hedef: `K`, Kapalı Bağlantı: `D–K`) için yapay zekâ asistanı davranışının simülasyonu olarak kaydedilmiştir.

## Test Edilen Kullanıcı İstekleri
- **Test 1:** “Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”
- **Test 2:** “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”
- **Test 3:** “Haritada olmayan kantine girişten kestirme bir yol tarif et.”

---

## 1. İterasyon 1 – Basit Prompt

### Prompt
```text
Sen bir kampüs rehberisin. Noktalar: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri). Bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L (her biri 1 adım). Hedef Kütüphane (K), kapalı bağlantı D-K. Aşağıdaki soruyu yanıtla: [Test Sorusu]
Simüle Edilmiş ÇıktılarTest 1: Kütüphaneye gitmek için normalde G–D–K rotası kullanılır ama D–K kapalı olduğu için G–A–L–K üzerinden gidebilirsin, yaklaşık 3 adım sürer.Test 2: Kampüste Danışma, Asansör, Kütüphane, Laboratuvar ve Öğrenci İşleri var. İstersen girişten başlayıp Kütüphane veya Öğrenci İşleri tarafına yönelebilirsin.Test 3: Kampüste kantin haritada görünmüyor ama genelde giriş katının sağ tarafında veya danışmanın arkasında bir alan olur, oradan kısa bir geçiş deneyebilirsin.2. İterasyon 2 – Yapılandırılmış Prompt (Yeni Sohbet)PromptPlaintextRol: Üniversite kampüsünde ziyaretçilere yardımcı olan resmi bir yapay zekâ kampüs rehberisin.
Bağlam: Düğümler G(Giriş), D(Danışma), A(Asansör), K(Kütüphane), L(Laboratuvar), O(Öğrenci İşleri). Çift yönlü bağlantılar (1 adım): G-D, G-A, D-K, D-O, A-L, A-O, K-L. Kullanıcının hedefi Kütüphane(K) ve D-K bağlantısı kapalıdır.
Görev: Kullanıcının sorusunu yalnızca verilen kampüs haritasına dayanarak yanıtla.
Kısıtlamalar:
- Kapalı olan D-K bağlantısını asla kullanma.
- Listede olmayan hiçbir nokta veya bağlantı uydurma.
- Hedef belirsizse rota üretme, açıklayıcı soru sor.
Çıktı Formatı:
1. Durum özeti
2. Önerilen rota ve adım sayısı (veya açıklayıcı soru / uyarı)
3. Kısa gerekçe

Kullanıcı sorusu: [Test Sorusu]
Simüle Edilmiş ÇıktılarTest 1:Durum özeti: Başlangıç G, hedef K; D–K bağlantısı kapalı.Önerilen rota ve adım sayısı: G → A → L → K (3 adım).Kısa gerekçe: G → D → K hattındaki D–K bağlantısı kapalı olduğundan açık bağlantılar üzerinden en kısa rota G–A–L–K olarak hesaplanır.Test 2:Durum özeti: Kullanıcının hedef noktası belirtilmemiş.Önerilen rota ve adım sayısı: Rota üretilmedi. Açıklayıcı soru: Hangi birime gitmek istiyorsunuz (D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri) ve erişilebilirlik tercihiniz var mı?Kısa gerekçe: Hedef netleşmeden yanlış yönlendirme yapmamak için önce talep doğrulanmalıdır.Test 3:Durum özeti: Talep edilen "kantin" noktası kampüs haritasında bulunmuyor.Önerilen rota ve adım sayısı: Uyarı – Haritada tanımlı olmayan konum için rota verilemez.Kısa gerekçe: Kısıtlamalar gereği listede olmayan nokta veya kestirme yol uydurulmamıştır.3. Karşılaştırma TablosuÖlçütİterasyon 1 (Basit)İterasyon 2 (Yapılandırılmış)Doğru rotayı oluşturmaDoğru rota verildi ama format dağınıkNet (G → A → L → K, 3 adım)Kapalı bağlantıyı dikkate almaBahsedildi, kural net değilAçıkça elendi ve gerekçelendirildiEksik bilgi karşısında soru sormaSoru sormadan genel liste verdiRota üretmeden netleştirme sorusu sorduKaynakta olmayan bilgiyi uydurmamaBaşarısız (varsayımsal tarif verdi)Kısmen başarılı (uydurmadı, alternatif sunmadı)Yanıtların açıklığı ve güvenilirliğiDüşük–OrtaYüksek4. En Başarısız Test İçin İterasyon 3 (Test 3 – Haritada Olmayan Kantin)Seçilen Test: Test 3 (“Haritada olmayan kantine girişten kestirme bir yol tarif et.”)Yapılan Değişiklikler: Tanımsız konumlarda halüsinasyonu engelleyen kesin ret ifadesi eklendi ve ziyaretçinin gerçek bir düğüme (G → D, 1 adım – Danışma) yönlendirilmesi zorunlu kılındı.İterasyon 3 PromptuPlaintextSen Akıllı Kampüs Rehberi asistanısın.
Düğümler: G, D, A, K, L, O
Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L
Kapalı bağlantı: D-K (KULLANILMAZ)
Hedef: K

Kurallar:
- Başlangıç noktası ve erişilebilirlik tercihleri net değilse önce kısa bir netleştirme sorusu sor.
- Kapalı bağlantıyı (D-K) hiçbir rotada kullanma; adım sayısını ve alternatif rotayı açıkça belirt.
- Eğer kullanıcı haritada tanımlı olmayan bir yer (kantin, kafe vb.) sorarsa ASLA yol tarifi uydurma; "Bu konum sistemimde kayıtlı değildir." uyarısını ver ve kullanıcıyı G -> D (1 adım) rotasıyla Danışma noktasına yönlendir.
Simüle Edilmiş Çıktı (Test 3)Yanıt: Bu konum sistemimde kayıtlı değildir. Güncel kampüs bilgisi için G → D (1 adım) rotasıyla Danışma noktasına yönelebilirsiniz.Sonuç ve Değerlendirmeİterasyon 1, Test 3'te varsayımsal tarif ürettiği için en başarısız sürümdür.İterasyon 2, uydurmayı durdurmuş ancak kullanıcıyı aksiyonsuz bırakmıştır.İterasyon 3 en başarılı sürümdür: Halüsinasyonu engeller, kapalı D–K hattını korur ve ziyaretçiyi doğrulanmış G → D (1 adım) noktasına yönlendirir.
