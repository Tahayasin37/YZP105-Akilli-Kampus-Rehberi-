# Görev 4: Bireysel Değerlendirme

## 1. Tabela Tanıma İşlemi İçin Hangi Makine Öğrenmesi Türü Kullanılabilir?
Kampüsteki yön tabelalarının (`K: Kütüphane`, `L: Laboratuvar`, `O: Öğrenci İşleri` vb.) önceden etiketlenmiş fotoğrafları kullanılarak model eğitileceği için bu problemde **Gözetimli Öğrenme (Supervised Learning)** yaklaşımı ve bu yaklaşımın alt dalı olan **Görüntü Sınıflandırma (Image Classification)** kullanılır. Eğer aynı karede birden fazla yön tabelasının yeri (koordinatı) da tespit edilecekse **Nesne Tespiti (Object Detection)** yöntemleri (ör. YOLO serisi) tercih edilebilir.

---

## 2. CNN ve Aktarımlı Öğrenme Bu Sistemde Nasıl Kullanılabilir?
- **Evrişimsel Sinir Ağları (CNN):** Ham tabela görüntülerindeki kenar, köşe, renk, ok yönü ve harf/sembol gibi görsel öznitelikleri otomatik olarak çıkararak sınıflandırma yapar. Geleneksel yöntemlere göre farklı ışık, gölge ve çekim açılarına karşı çok daha dayanıklıdır.
- **Aktarımlı Öğrenme (Transfer Learning):** Bir üniversite kampüsünde her tabela için binlerce fotoğraf toplamak zor ve maliyetlidir. Bu nedenle ImageNet gibi büyük veri setlerinde önceden eğitilmiş bir model (ör. *MobileNet*, *ResNet* veya *EfficientNet*) alınır; modelin alt katmanlarındaki temel görsel özellik çıkarıcılar korunur ve yalnızca son sınıflandırma katmanı kampüs tabelaları (`K`, `L`, `O`) için yeniden eğitilir (*fine-tuning*). Bu sayede az veriyle ve düşük donanım maliyetiyle yüksek başarı elde edilir.

---

## 3. 1966 Yılında Geliştirilen ELIZA ile Günümüzdeki Büyük Dil Modelleri (LLM) Arasındaki Temel Fark Nedir?
- **ELIZA (1966):** Önceden elle yazılmış basit **anahtar kelime eşleştirme ve kalıp/şablon değiştirme kurallarıyla** çalışır. Kullanıcının ne demek istediğini veya cümlenin bağlamını anlamaz; yalnızca belirli kelimeleri yakalayıp soru/kalıp üretir.
- **Günümüzdeki LLM'ler:** Milyarlarca parametreye sahip derin sinir ağları ve **dikkat (attention / Transformer)** mekanizmalarıyla metnin tamamını bağlamsal olarak işler. Kampüs rehberi senaryosunda *"Bir yere gitmem gerekiyor ama nereye gideceğimi bilmiyorum"* gibi dolaylı veya eksik ifadeleri anlayıp açıklayıcı soru üretebilir; kapalı bağlantı (`D–K`) gibi kısıtlamaları metin içinde takip edebilir.

---

## 4. Kampüs Rehberinde Hangi Durumlarda Kural Tabanlı Sistemler Tercih Edilebilir?
Yapay zekânın esnekliğine değil, **kesinliğe ve sıfır hataya** ihtiyaç duyulan durumlarda kural tabanlı (deterministik) sistemler tercih edilmelidir:
1. **Kapalı Bağlantı Engelleme:** `D–K` bağlantısı kapalı olduğunda bu kenarın rotadan kesin olarak çıkarılması (`IF D–K == KAPALI THEN kullanma`).
2. **En Kısa Yol ve Adım Hesabı:** Kampüs grafında BFS algoritmasıyla kesin adım sayısının (`G → A → L → K`, 3 adım) hesaplanması.
3. **Harita Dışı Konum Kontrolü:** Kantin gibi sistemde kayıtlı olmayan bir yer sorulduğunda uydurma yapmadan sabit ret mesajı verilmesi ve `G → D` (1 adım) Danışma yönlendirmesi yapılması.
4. **Güven Eşiği ve Acil Durumlar:** Tabela tanıma güven skorunun `%80` altında kalması durumunda otomatik kabulün durdurulması veya acil durum tahliye rotalarının değiştirilemez biçimde sunulması.

---

## 5. Yapay Zekânın Yanlış Yönlendirme Yapması Nasıl Önlenebilir?
- **Hibrit Doğrulama Katmanı (LLM + Graf Algoritması):** Büyük dil modelinin önerdiği rotanın kullanıcıya gösterilmeden önce arka planda deterministik bir **BFS** algoritmasıyla doğrulanması.
- **Kısıtlı ve Güncel Bilgi Kaynağı (RAG):** Asistanın yalnızca güncel kampüs haritasına ve kapalı yol listesine bağlı çalışmasının sağlanması; halüsinasyon yasağı içeren yapılandırılmış promptların (İterasyon 3) kullanılması.
- **Güven Eşiği ve Kalibrasyon:** Tabela tanıma modelinde sadece `%80` üzeri skorların kabul edilmesi ve modelin aşırı özgüvenli (*overconfident*) tahminlerini azaltmak için güven skoru kalibrasyonu uygulanması.
- **Anlık Veri Güncellemesi ve Geri Bildirim:** Geçici tadilat ve kapalı koridorların sisteme anlık işlenmesi ve kullanıcıların hatalı yönlendirmeleri bildirebileceği bir mekanizma kurulması.

---

## 6. Kullanıcıların Kişisel Verilerini Korumak İçin Hangi Önlemler Alınmalıdır?
- **Veri Minimizasyonu:** Ziyaretçilerden ad, soyad, telefon veya gereksiz kimlik bilgisi talep edilmemelidir.
- **Görüntü Anonimleştirme ve Saklamama:** Tabela tanımak için kamera kullanıldığında görüntüler mümkünse cihaz üzerinde (*on-device / edge*) işlenmeli, karelerdeki yüz/kişi bilgileri anonimleştirilmeli ve ham görüntüler sunucuda saklanmadan silinmelidir.
- **İletişim Güvenliği ve Şifreleme:** Kullanıcı–asistan yazışmaları ve geçici konum verileri şifrelenerek (TLS/AES) iletilmeli ve belirli bir süre sonra otomatik temizlenmelidir.
- **KVKK Uyumu:** Sistem, 6698 sayılı Kişisel Verilerin Korunması Kanunu ilkelerine (açık rıza, amaçla sınırlılık, ölçülülük ve aydınlatma yükümlülüğü) uygun çalıştırılmalıdır.

---

## 7. Gerçekleştirdiğiniz Deneylerde Karşılaştığınız En Önemli Hata Nedir?
- **Model Tarafında:** Görev 2'deki **Örnek 2** en kritik hatadır. Gerçek sınıf **`L` (Laboratuvar)** olmasına rağmen model **%84 gibi yüksek bir güven skoruyla yanlışlıkla `K` (Kütüphane)** tahmini yapmıştır. Eşik `%80` olduğu için sistem bu yanlış tahmini otomatik kabul etmiş ve ziyaretçiyi yanlış yönlendirme riski doğurmuştur.
- **Prompt Tarafında:** Görev 3'teki **İterasyon 1 (Basit Prompt)** deneyinde Test 3 (*haritada olmayan kantin*) sorulduğunda modelin harita dışı bir mekân için **varsayımsal/uydurma yol tarifi** üretmesi (halüsinasyon) ve kapalı bağlantıları katı biçimde denetlememesi en önemli hata olmuştur.

---

## 8. Sistemin Hangi Durumlarda İnsan Kontrolüne İhtiyaç Duyacağını Açıklayınız?
1. **Düşük Güven Skorlu Tahminler:** Görev 2'de olduğu gibi tabela tanıma güven skorunun **%80'in altında** kaldığı durumlar (**Örnek 4: %55** ve **Örnek 6: %52**).
2. **Çelişkili veya Yüksek Riskli Yönlendirmeler:** Model yüksek güven skoru verse bile (`Örnek 2: %84`) rota bilgisiyle veya bir önceki tabelayla çelişki oluştuğunda.
3. **Belirsiz, Karmaşık veya Acil Talepler:** Kullanıcının nereye gideceğini bilmemesi, engelli/erişilebilirlik özel ihtiyacı belirtmesi ya da acil durum/güvenlik yardımı istemesi.
4. **Harita Dışı veya Ani Değişiklikler:** Sistemde tanımlı olmayan bir yer (kantin, kafe vb.) sorulduğunda veya kampüste ani tadilat/kapalı yol bildirildiğinde kullanıcının **Danışma (`D`)** birimine ve görevli personele yönlendirilmesi gerekir.
