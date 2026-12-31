# YZP105 – Akıllı Kampüs Rehberi

## 1. Çalışmanın Amacı
Bu çalışma, bir üniversite kampüsünde ziyaretçilere yönlendirme sağlayan, yön tabelalarını görüntü işleme ile tanıyan ve kullanıcı sorularını yanıtlayan bir **Akıllı Kampüs Rehberi** yapay zekâ asistanının karar verme süreçlerini incelemek amacıyla hazırlanmıştır. Kapsamda:
- Kampüs grafı üzerinde en kısa rota ve alternatif rota analizi (BFS vs. DFS),
- Durumsal `IF–THEN` karar kurallarının tanımlanması,
- Tabela tanıma modelinin doğruluk (`Accuracy`), hedef sınıf kesinliği (`Precision`) ve güven eşiği (`%80`) analizi,
- Prompt mühendisliği iterasyonlarının halüsinasyon ve kapalı bağlantı kriterlerine göre karşılaştırılması,
- Etik, KVKK, mimari ve insan-döngüde (HITL) denetim değerlendirmeleri yer almaktadır.

## 2. Öğrenci ve Grup Bilgisi
- **Öğrenci:** Taha Yasin Özçelik
- **Kurum / Program:** Bartın Üniversitesi – Robotik ve Yapay Zekâ
- **Çalışma Biçimi:** Bireysel çalışma
- **Senaryo Grubu:** Çift son rakam grubu
  - **Başlangıç Noktası:** `G` (Giriş)
  - **Hedef Nokta:** `K` (Kütüphane)
  - **Kapalı Bağlantı:** `D – K` (Danışma – Kütüphane)

## 3. Kullanılan Yapay Zekâ Aracı
- **Araç:** Google Gemini (Aralık 2026 oturumları; yeni sohbet izolasyonu uygulanmıştır)
- **Not:** Model çıktılarının ham kısımları yorumlardan ayrı tutulmuştur; kod eğitimi veya arayüz geliştirme zorunluluğu olmaksızın dokümantasyon odaklı yürütülmüştür.

## 4. Depo Dosya Haritası
| Dosya / Klasör | İçerik |
| :--- | :--- |
| `README.md` | Çalışmanın amacı, bireysel grup bilgisi, araç ve depo yapısı. |
| `rota_ve_kurallar.md` | Görev 1: Graf modeli, açık/kapalı rotalar, BFS/DFS, `IF–THEN` kuralları. |
| `model_analizi.md` | Görev 2: Tahmin matrisi, `Accuracy`, `Precision_K`, `%80` eşiği, güven hatası. |
| `prompt_deneyleri.md` | Görev 3: 3 iterasyon prompt, test istekleri, gerçek çıktılar ve kıyas. |
| `bireysel_degerlendirme.md` | Görev 4: 8 sorunun kampüs rehberi bağlamında kapsamlı yanıtları. |
| `kanitlar/` | İsteğe bağlı ekran görüntüleri ve test kanıtları (kişisel veri içermemelidir). |
