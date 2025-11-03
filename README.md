#  Makine Öğrenmesi ile Fiyat Tahmin Modeli (Regression Pipeline)

Bu proje, herhangi bir veri seti üzerinde **fiyat / değer tahmini** yapmayı amaçlayan **genel bir makine öğrenmesi regresyon çalışma şablonudur**.  
Modelleme süreci; veri ön işleme, encoding, model eğitimi, metrik hesaplama ve performans karşılaştırma aşamalarını içerir.

---

##  Proje Amacı
- Ham veriyi analiz etmek ve temizlemek
- Kategorik değişkenleri uygun tekniklerle **encoding** etmek
- **4 farklı regresyon modelini** karşılaştırmak:
  - Linear Regression
  - Random Forest Regressor
  - Gradient Boosting Regressor
  - Support Vector Regressor (SVR)
- Her model için performans skorlarını hesaplamak:
  - **MAE**, **MSE**, **RMSE**, **R²**
- Model katsayılarını ve yorumlarını incelemek
- Gerçek değerler ve tahmin sonuçlarını **grafik ile görselleştirmek**

---

##  Veri Yapısı
Veri seti, sayısal ve kategorik özellikler içerebilir.  
Hedef değişken, sürekli bir sayısal değer olmalıdır (örneğin fiyat, kira, satış değeri, üretim maliyeti, vb.).

---

##  Kullanılan Encoding Yöntemleri
| Encoding Türü | Ne Zaman Kullanılır? | Açıklama |
|--------------|---------------------|---------|
| **OneHot Encoding** | Kategoriler sıradan değilse | Her kategori için ayrı sütun oluşturur |
| **Ordinal Encoding** | Kategoriler sıralı ise | Kategorileri 1,2,3... şeklinde sırayla kodlar |
| **Frequency Encoding** | Çok kategori varsa | Kategoriyi veri içindeki sıklığı ile kodlar |
| **Target Encoding** | Hedef değişkenle güçlü ilişki varsa | Kategoriyi hedef ortalamasıyla kodlar |

---

## 🔬 Model Performans Ölçütleri
| Metrik | Açıklama |
|-------|---------|
| **MAE** | Ortalama mutlak hata |
| **MSE** | Kare hata ortalaması |
| **RMSE** | Hatanın kök ortalaması |
| **R²** | Modelin açıklama gücü |

---

##  Model Performans Karşılaştırma Grafiği
Eğitim sonunda aşağıdaki grafik oluşturulur:

- **Gerçek değer vs Tahmin edilen değer dağılımı**
- Kırmızı kesikli çizgi → “mükemmel tahmin” çizgisi

Bu grafik, modelin isabet düzeyini görsel olarak anlamayı sağlar.

---

##  En İyi Model Seçimi
Eğitim sonrası çıktı:

