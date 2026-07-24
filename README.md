# Makine Öğrenmesi Final Ödevi – Müşteri Ayrılma Tahmini (Customer Churn)

**Hazırlayan:** [Adınız Soyadınız]  
**Mail Konusu:** Makine Öğrenmesi Final Ödev – [Selay Satıcı]  

---

## 📌 1. Projenin Amacı ve Problem Tanımı
Bu projede, bir telekomünikasyon şirketinin müşteri davranış verileri kullanılarak hangi müşterilerin şirketi terk etme (Churn) eğiliminde olduğu tahmin edilmiştir.
- **Problem Türü:** İkili Sınıflandırma (Binary Classification)
- **Hedef Değişken (Target):** `Churn` (0: Şirkette Kalıyor, 1: Ayrıldı)

---

## 📊 2. Veri İnceleme ve Ön İşleme Adımları
1. **Eksik Değer Temizliği:** `Total_Charges` değişkenindeki eksik veriler serinin medyan değeri ile dolduruldu.
2. **Categorical Encoding:** Kategorik olan sözleşme türü ve ödeme yöntemi değişkenleri `One-Hot Encoding` ile dönüştürüldü.
3. **Aykırı Değer (Outlier) İşleme:** `Support_Calls` sütunundaki aykırı değerler IQR üst sınırına baskılandı (Capping).
4. **Öznitelik Mühendisliği (Feature Engineering):**
   - `Avg_Calls_Per_Month`: Aylık ortalama destek çağrısı sayısı.
   - `Loyalty_Segment`: Müşterilik süresine göre segmentasyon.
5. **Öznitelik Seçimi:** ANOVA F-testi (`SelectKBest`) ile hedef değişkenle en yüksek ilişkili 6 öznitelik seçildi.
6. **Veri Ölçekleme:** Model eğitimi öncesinde sayısal veriler `StandardScaler` ile ölçeklendi.

---

## ⚙️ 3. Model Eğitimi ve Karşılaştırma
Veri seti %70 Train, %15 Validation ve %15 Test olarak ayrıldı (`stratify` kullanıldı). Üç farklı model eğitilip doğrulama kümesinde karşılaştırıldı:

| Model | Validation Accuracy | Validation F1-Score |
|---|---|---|
| Logistic Regression | ~0.68 | ~0.55 |
| K-Nearest Neighbors (KNN) | ~0.65 | ~0.48 |
| **Random Forest** | **~0.74** | **~0.62** |

---

## 🎯 4. Hiperparametre Ayarlama ve Test Performansı
Validation aşamasında en iyi sonucu veren **Random Forest** modeli için `GridSearchCV` kullanılarak `n_estimators`, `max_depth` ve `min_samples_split` parametreleri optimize edildi.

### Test Kümesi Performansı:
- **Accuracy:** ~0.73
- **Precision:** ~0.67
- **Recall:** ~0.57
- **F1-Score:** ~0.61

---

## 🔍 5. Açıklanabilirlik ve Sonuç Değerlendirmesi
- **Feature Importance:** Model kararlarında en etkili iki değişken **Müşterilik Süresi (Tenure)** ve **Destek Çağrıları (Support Calls)** olmuştur.
- **Yorum:** Müşteri kalıcılığında müşteri yaşı ve destek hizmeti kalitesinin kritik olduğu gözlemlenmiştir. Veri seti büyütülerek model başarımı daha da artırılabilir.
