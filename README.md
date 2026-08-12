# Çalışan Verisi Analizi

Bu proje, bir çalışan veri seti (`calisan_data.csv`) üzerinde yaptığım keşifsel veri analizi (EDA) ve maaş tahmini ödevidir. Pandas, Matplotlib ve Seaborn kullanarak veriyi inceledim, görselleştirdim ve son olarak basit makine öğrenmesi modelleriyle maaş tahmini yapmayı denedim.

## Veri Seti

Veri setinde 2445 çalışana ait aşağıdaki sütunlar bulunuyor:

- `Isimler`, `Soyisimler` — çalışan adı/soyadı
- `TelefonTuru` — operatör (Türk Telekom, Vodafone, Türkcell, Sabit)
- `Departman` — çalışılan departman (Yazılım Geliştirme, Mali İşler, İnsan Kaynakları, Müşteri İlişkileri ve Satış, Yönetim)
- `Sehir` — çalışılan şehir (İstanbul, Ankara, Kocaeli, Bursa)
- `DogumTarihi` — doğum tarihi
- `Maas` — aylık maaş
- `Telefon` — telefon numarası
- `mail` — e-posta adresi

> Not: Veri seti dosyası (`calisan_data.csv`) bu repoya dahil edilmemiştir, notebook'u çalıştırmak için aynı klasöre kendi CSV dosyanızı eklemeniz gerekir.

## Yapılanlar

1. **Veri inceleme:** `head()`, `tail()`, `info()`, `describe()` ile veri setinin genel yapısını inceledim.
2. **Eksik/tekrar eden veri kontrolü:** `isnull()` ve `duplicated()` ile veri setinde eksik ya da tekrar eden satır olmadığını doğruladım.
3. **Gruplama analizleri:** Şehirlere göre ortalama maaşları, departman ve şehir bazında çalışan sayılarını hesapladım.
4. **Görselleştirme:** Seaborn ile
   - şehirlere göre ortalama maaş bar grafiği,
   - departmanlara göre çalışan dağılımı,
   - maaş dağılımı boxplot'u
   oluşturdum.
5. **Encoding:** Kategorik sütunları (`Departman`, `Sehir`, `TelefonTuru`) `pd.get_dummies` ile sayısala çevirdim.
6. **Modelleme:** Maaşı tahmin etmek için Linear Regression ve Random Forest Regressor modellerini eğitip R² skoruyla karşılaştırdım.

## Sonuçlar

| Model | R² Skoru |
|---|---|
| Linear Regression | ~0.107 |
| Random Forest Regressor | ~0.089 |

R² skorlarının düşük çıkması, mevcut özelliklerin (departman, şehir, telefon türü gibi) maaşı açıklamakta yetersiz kaldığını gösteriyor. Muhtemelen maaşı belirleyen asıl etkenler (kıdem, pozisyon seviyesi, performans vb.) veri setinde yer almıyor.

## Kullanılan Kütüphaneler

- pandas
- matplotlib
- seaborn
- scikit-learn

## Dosyalar

- `calisan_analizi.ipynb` — analiz ve modelleme çalışmasının bulunduğu notebook
