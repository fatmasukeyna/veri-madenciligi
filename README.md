# Veri Madenciliği: Müşteri Kaybı Analizi

Bu proje, telekom müşterilerinin aboneliğini sonlandırma (churn) durumunu veri madenciliği yöntemleriyle inceler. Amaç; veriyi tanımak, temizlemek, görselleştirmek, sınıflandırma modelleri kurmak ve sonuçları yorumlamaktır. Eğitim amaçlı veri kümesi sentetik olarak üretilmiştir; gerçek müşteri bilgisi içermez.

## İçerik

- `data/customers.csv`: Tekrarlanabilir tohumla oluşturulmuş 1.200 satırlık örnek veri.
- `notebooks/01_veri_madenciligi.ipynb`: Türkçe, adım adım analiz ve modelleme defteri.
- `src/analiz.py`: Notebook dışından çalıştırılabilen analiz betiği.
- `outputs/`: Analiz çalıştırılınca oluşan metrikler ve grafikler.

## Kurulum ve çalıştırma

Python 3.10 veya üstü önerilir.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python src/analiz.py
jupyter notebook notebooks/01_veri_madenciligi.ipynb
```

Notebook hücrelerini sırayla çalıştırın. Model değerlendirmesinde stratified train/test ayrımı, ön işleme pipeline'ı ve sınıf dengesizliği için `class_weight` kullanılır. Ölçüt olarak accuracy yanında precision, recall, F1 ve ROC-AUC raporlanır.

## Veri sözlüğü

| Değişken | Açıklama |
|---|---|
| musteri_no | Sentetik müşteri numarası; model girdisi değildir |
| yas | Müşteri yaşı |
| aylik_ucret | Aylık abonelik ücreti |
| kullanim_gb | Aylık internet kullanımı (GB) |
| sozlesme_ayi | Mevcut sözleşmenin süresi (ay) |
| destek_talebi | Son dönemdeki destek talebi sayısı |
| odeme_tipi | Ödeme yöntemi |
| internet_paketi | İnternet paketi türü |
| churn | Aboneliği sonlandırdı (1=evet, 0=hayır); hedef değişken |

## Yöntem

Eksik değerler medyan/mod ile doldurulur, sayısal değişkenler standardize edilir ve kategoriler one-hot kodlanır. Lojistik regresyon ve karar ağacı aynı eğitim/test bölmesinde karşılaştırılır. Test kümesi model seçimi için kullanılmadığından sonuçlar yalnızca bu sentetik veri üretim süreci için geçerlidir; gerçek hayata genellenemez.

## Kaynak ve özgünlük

Proje, [Telecom Customer Churn Prediction](https://github.com/EmreBEYS/Telecom-Customer-Churn-Prediction) ve [Python Data Mining Exercises](https://github.com/EmreBEYS/python-data-mining-exercises) depolarındaki konu ve öğretici akıştan esinlenerek bağımsız biçimde hazırlanmıştır. Kaynak kod ve veri bu depolardan kopyalanmamıştır.

## Lisans

MIT Lisansı. Ders teslimi öncesinde dersin istediği lisans/atıf kurallarını kontrol edin.
