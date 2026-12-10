# Veri Madenciliği

## Proje Özeti
Bu repo veri madenciliği dersi kapsamında yapılan çalışmaları içermektedir. Çalışmalar Sakarya Uygulamalı Bilimler Üniversitesi Teknoloji Fakültesi Bilgisayar Mühendisliği bölümü Veri Madenciliği dersi için hazırlanmıştır ve iki bölümden oluşur:

- **Vize çalışması:** Yapay veri setleri üzerinde kümeleme (K-Means, Gauss Karışım Modeli, hiyerarşik kümeleme), optimal küme sayısının otomatik belirlenmesi, kütüphane kullanmadan temel bileşenler analizi (PCA) ve Yerel Doğrusal Gömme (LLE) ile boyut indirgeme.
- **Proje ödevi:** İkinci el araç ilanlarından oluşan veri seti üzerinde veri ön işleme, keşifsel veri analizi ve regresyon modelleriyle araç fiyat tahmini.

## İçerik
| Dosya | Açıklama |
|---|---|
| `veri_madenciligi_vize.ipynb` | Vize sorularının çözümleri: kümeleme, küme sayısı seçimi, anomali tespiti, hiyerarşik kümeleme, PCA ve LLE |
| `Rapor.pdf` | Vize çalışmasının raporu |
| `ODEV.ipynb` | Proje ödevi: araç ilanı verisinin temizlenmesi, analizi ve fiyat tahmini |
| `ÖDEV_RAPOR.pdf` | Proje ödevinin raporu |

## Vize Çalışması

### Veri Setleri
- `make_blobs` ile 4 merkezli, 1000 örnekli iki boyutlu veri (merkezlerin standart sapmaları rastgele belirlenir).
- `make_moons` ile 1000 örnekli, 0,05 gürültülü iki yarım ay biçiminde veri.
- `make_s_curve` ile 1500 örnekli üç boyutlu S eğrisi.

### Yöntem
- **Optimal küme sayısı:** Dirsek yöntemi (WCSS), Gap istatistiği, Silhouette skoru (k = 2-20) ve Gauss Karışım Modeli ile BIC (k = 1-10) hesaplanmıştır. Silhouette ve BIC yöntemlerinin önerdiği değerlerden büyük olanı nihai k olarak seçilmektedir.
- **Kümeleme:** Belirlenen k ile K-Means ve Gauss Karışım Modeli uygulanmış, her noktanın iki yöntemdeki küme etiketleri karşılaştırılmıştır. Hiçbir kümeye ait olmayan noktalar için -1 anomali etiketi tanımlanmıştır; K-Means ve Gauss Karışım Modeli her noktayı bir kümeye atadığından kayıtlı çıktıda anomali olarak işaretlenen nokta bulunmamaktadır.
- **Hiyerarşik kümeleme:** Ward bağlantılı birleştirici (agglomerative) kümeleme uygulanmış; dendrogram üzerinde en yüksek birleşme uzaklığının 0,7 katı eşik alınarak küme sayısını otomatik hesaplayan bir fonksiyon yazılmıştır.
- **make_moons verisi:** Complete bağlantılı hiyerarşik kümeleme ve dendrogram ile iki kümeye ayrılmıştır.
- **PCA:** Hazır kütüphane fonksiyonu kullanılmadan, NumPy ile veriyi merkezleme, kovaryans matrisi, özdeğer-özvektör hesabı ve en büyük iki bileşene izdüşüm adımlarıyla S eğrisi 2 boyuta indirgenmiştir. Aynı işlem, noktalar arası uzaklıklardan oluşturulan 1500 x 1500 uzaklık matrisine de uygulanmıştır.
- **LLE:** S eğrisi 5, 10, 20, 30, 50 ve 100 komşu sayılarıyla 2 boyuta indirgenerek komşu sayısının sonuca etkisi görselleştirilmiştir. İndirgenmiş uzayda en uzak iki nokta bulunmuş ve yeni bir noktanın şeklin içinde veya üzerinde olup olmadığını denetleyen bir fonksiyon yazılmıştır.

### Sonuçlar
Aşağıdaki değerler `veri_madenciligi_vize.ipynb` içindeki kayıtlı çıktılardan alınmıştır. Veri rastgele üretildiği için yeniden çalıştırıldığında değerler değişebilir.

- Silhouette skoruna göre en iyi küme sayısı 3 (0,7691), k=4 için skor 0,7667 bulunmuştur.
- BIC yöntemine göre en uygun küme sayısı 4 bulunmuş ve nihai küme sayısı k=4 olarak belirlenmiştir.
- Dendrogram eşik fonksiyonu 2 küme önermiştir.
- PCA ile 2 boyuta indirgenmiş S eğrisinde en uzak iki nokta arasındaki uzaklık 4,0221 bulunmuştur.

## Proje Ödevi: Araç Fiyat Tahmini

### Veri Seti
- Ders kapsamında verilen `arac_ilanlari.csv` dosyası kullanılmıştır. Ödev raporuna göre veri seti Sahibinden.com üzerindeki ilanlardan derlenmiştir. Veri dosyası depoda bulunmamaktadır.
- 556.756 ilan ve 9 sütun: ilan numarası, ilan başlığı, fiyat, para birimi, ilan tarihi, ilan kategorisi, araç etiketleri (marka, seri, model), ilan konumu ve araç özellikleri (kilometre, model yılı, yakıt tipi, motor gücü, vites tipi).
- Veride 6 marka (Renault, Volkswagen, Audi, Opel, Citroën, Isuzu) ve 266 farklı model bulunmaktadır. Tüm fiyatlar TL cinsindendir.

### Yöntem
- **Ayrıştırma:** Sözlük yapısındaki araç etiketlerinden marka, seri ve model; liste yapısındaki araç özelliklerinden kilometre, model yılı, yakıt tipi, motor gücü ve vites tipi sütunları çıkarılmış, ilan konumu il ve ilçe olarak ayrılmıştır.
- **Temizleme:** Analize katkısı olmayan sütunlar (ilan başlığı, kategori, para birimi) çıkarılmış; kilometre, model yılı ve motor gücü sayısal biçime dönüştürülmüştür.
- **Keşifsel analiz:** Model ve markaya göre ilan sayıları, fiyat dilimlerine (ucuz, orta, pahalı) göre model dağılımları, kategorik ve sayısal değişkenlerin fiyatla ilişkisi incelenmiştir.
- **Aykırı değerler:** Her araç modeli için ortalamanın 0,75 standart sapma altı ve 0,80 standart sapma üstü dışında kalan fiyatlar çıkarılmış, veri 521.009 ilana inmiştir.
- **Öznitelik mühendisliği:** Araç yaşı (ilan yılı - model yılı) ve yıpranma değeri (kilometre / araç yaşı) türetilmiş; yakıt ve vites tipi one-hot kodlanmış, diğer sütunlar LabelEncoder ile sayısallaştırılmıştır.
- **Modelleme:** Veri %80 eğitim / %20 test olarak ayrılmış; Doğrusal Regresyon, Random Forest, XGBoost ve Gradient Boosting regresyon modelleri karşılaştırılmıştır.
- Rapora göre, Gradient Boosting modeli daha az değişkenle yeniden eğitilerek kullanıcı girdisine göre fiyat öneren bir sistem oluşturulmuştur; bu bölümün kodu notebook'ta yer almamaktadır.

### Sonuçlar
Aşağıdaki değerler `ODEV.ipynb` içindeki kayıtlı çıktılardan alınmıştır (test kümesi):

| Model | R² | MSE |
|---|---|---|
| Doğrusal Regresyon | 0,9110 | 623.797,82 |
| Random Forest | 0,9661 | 237.272,19 |
| XGBoost | 0,9666 | 234.007,29 |
| Gradient Boosting | 0,9567 | - |

- Notebook'taki karşılaştırma tablosunda Gradient Boosting için XGBoost'un MSE ve R² değerleri yer almaktadır; çünkü bu hücrede metrikler Gradient Boosting tahminleri yerine bir önceki modelin tahminleri üzerinden hesaplanmıştır. Gradient Boosting için tabloda yalnızca modelin kendi `score` çıktısı verilmiştir.
- Fiyat sütunu da LabelEncoder ile dönüştürüldüğü için hedef değişken fiyatın kendisi değil, fiyat değerlerinin sıra kodudur; MSE değerleri bu ölçektedir.
- Eğitim/test ayrımında sabit `random_state` kullanılmadığından raporda verilen değerler notebook çıktısından küçük farklarla ayrılmaktadır.

## Kurulum ve Çalıştırma
1. Notebook'ları Google Colab veya Jupyter ile açın.
2. Gerekli kütüphaneleri kurun:
   ```bash
   pip install numpy pandas matplotlib seaborn plotly missingno scikit-learn scipy statsmodels xgboost lightgbm tabulate
   ```
3. Vize notebook'u veri setlerini kendisi ürettiği için doğrudan çalıştırılabilir.
4. Proje ödevi için `arac_ilanlari.csv` dosyasını Google Drive'a yükleyin ve `ODEV.ipynb` içindeki `veri_yolu` değişkenini dosyanın konumuna göre düzenleyin.

## Klasör Yapısı

```
├── veri_madenciligi_vize.ipynb   # Vize: kümeleme, PCA, LLE
├── Rapor.pdf                     # Vize raporu
├── ODEV.ipynb                    # Proje ödevi: araç fiyat tahmini
├── ÖDEV_RAPOR.pdf                # Proje ödevi raporu
└── README.md
```

## Kullanılan Teknolojiler
- Python
- Jupyter Notebook, Google Colab
- NumPy, Pandas, SciPy
- scikit-learn
- XGBoost
- statsmodels
- Matplotlib, Seaborn, Plotly
