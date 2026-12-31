### 3. `model_analizi.md`
```markdown
# Görev 2: Yön Tabelası Tanıma Modeli Analizi

## 1. Test Sonuçları ve Doğru/Yanlış Sınıflandırması

| Örnek | Gerçek Sınıf | Tahmin | Güven Skoru | Sonuç | %80 Eşiği Kararı |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | `K` | `K` | %93 | **Doğru** | Otomatik Kabul |
| 2 | `L` | `K` | %84 | **Yanlış** | Otomatik Kabul *(Hatalı)* |
| 3 | `O` | `O` | %92 | **Doğru** | Otomatik Kabul |
| 4 | `K` | `L` | %55 | **Yanlış** | İnsan Kontrolü |
| 5 | `L` | `L` | %95 | **Doğru** | Otomatik Kabul |
| 6 | `O` | `K` | %52 | **Yanlış** | İnsan Kontrolü |

- **Doğru Tahminler:** Örnek 1, Örnek 3, Örnek 5 (Toplam **3**)
- **Yanlış Tahminler:** Örnek 2, Örnek 4, Örnek 6 (Toplam **3**)

---

## 2. Doğruluk Oranı (Accuracy) Hesabı

$$\text{Accuracy} = \frac{\text{Doğru Tahmin Sayısı}}{\text{Toplam Örnek Sayısı}} = \frac{3}{6} = 0{,}50 \text{ (\%50)}$$

---

## 3. Hedef Sınıf (`K` – Kütüphane) İçin Precision Hesabı

$$\text{Precision}_K = \frac{TP_K}{TP_K + FP_K}$$

- **TP (True Positive – Gerçekte `K`, Tahmin `K`):** Örnek 1 → **1**
- **FP (False Positive – Gerçekte `K` değil, Tahmin `K`):** Örnek 2 (gerçek `L`) ve Örnek 6 (gerçek `O`) → **2**

$$\text{Precision}_K = \frac{1}{1 + 2} = \frac{1}{3} \approx 0{,}333 \text{ (\%33,33)}$$

---

## 4. İnsan Kontrolüne Gönderilecek Örnekler (%80 Eşiği)

Sistem kuralına göre güven skoru **%80 ve üzeri** olan tahminler otomatik kabul edilir, **%80 altı** olanlar insan kontrolüne gönderilir:

- **İnsan kontrolüne gönderilenler:**
  - **Örnek 4** (Gerçek `K`, tahmin `L`, güven skoru **%55**)
  - **Örnek 6** (Gerçek `O`, tahmin `K`, güven skoru **%52**)

---

## 5. Yüksek Güven Skoruna Rağmen Yanlış Tahmin ve Nedeni

- **İlgili Örnek:** **Örnek 2** (Gerçek sınıf `L`, tahmin `K`, güven skoru **%84**).
- **Neden Yüksek Güven Skoru Her Zaman Doğruluk Anlamına Gelmez?**
  1. Güven skoru (ör. softmax çıktısı) modelin gerçekten haklı olduğunu değil, mevcut sınıflar arasında bir tanesine **ne kadar eğilimli olduğunu** gösterir.
  2. Tabelalar arası görsel benzerlik (yazı tipi, renk, ışık yansıması, açı bozulması) modelin yanlış bir sınıfa ait özellikleri yüksek olasılıkla eşleştirmesine yol açabilir.
  3. Eğitim verisinde sınıf dengesizliği veya yetersiz örnek varsa model aşırı özgüvenli (overconfident) yanlış tahminler üretebilir.
