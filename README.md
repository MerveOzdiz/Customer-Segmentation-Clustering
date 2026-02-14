# 🛍️ Customer Segmentation (K-Means Clustering)

Bu proje, bir alışveriş merkezinin müşteri verilerini kullanarak, makine öğrenmesi algoritmalarıyla müşteri segmentasyonu (gruplama) yapmayı amaçlar.

## 🎯 Proje Hakkında
Pazarlama stratejilerini belirlemek için **Gözetimsiz Öğrenme (Unsupervised Learning)** teknikleri kullanılmıştır. Müşterilerin "Yıllık Gelir" ve "Harcama Puanı" verileri analiz edilerek benzer davranış gösteren kitleler tespit edilmiştir.

## 🛠 Kullanılan Teknolojiler
* **Python**
* **Scikit-Learn:** K-Means Algoritması
* **Pandas & NumPy:** Veri Analizi
* **Seaborn & Matplotlib:** Veri Görselleştirme

## 📊 Metodoloji
1. **Veri Analizi:** Müşteri dağılımı görselleştirildi ve doğal gruplar incelendi.
2. **Optimizasyon (Elbow Method):** En ideal küme sayısını bulmak için "Dirsek Yöntemi" uygulandı ve **K=5** (5 Grup) olması gerektiği matematiksel olarak kanıtlandı.
3. **Modelleme:** K-Means algoritması ile müşteriler 5 farklı segmente ayrıldı:
   - 🏆 **Şampiyonlar:** Yüksek Gelir - Yüksek Harcama
   - 😴 **Potansiyelliler:** Yüksek Gelir - Düşük Harcama
   - 💸 **Savurganlar:** Düşük Gelir - Yüksek Harcama
   - 🛡️ **Tutumlu:** Düşük Gelir - Düşük Harcama
   - 😐 **Ortalama:** Orta Gelir - Orta Harcama
