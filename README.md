# Akbank Bootcamp - Cat vs Dog Classification  

## Proje Hakkında  
Bu proje, **Akbank - Global AI Hub Bootcamp** kapsamında hazırlanmıştır.  
Amaç, **Convolutional Neural Networks (CNN)** kullanarak **kedi ve köpek görsellerini sınıflandırmak** ve farklı hiperparametre ayarlarının model performansına etkisini gözlemlemektir.  

## Projenin Amacı  
- Görsel veri üzerinden **ikili sınıflandırma (binary classification)** problemi çözmek.  
- CNN tabanlı derin öğrenme modelini **tasarlamak, eğitmek ve optimize etmek**.  
- Modelin başarımını **accuracy, loss, precision, recall ve F1-score** gibi metriklerle değerlendirmek.  
- Sonuçları **Grad-CAM** gibi yorumlama yöntemleriyle görselleştirmek.  

## Veri Seti  
- **Dataset:** [Dogs vs Cats](https://www.kaggle.com/c/dogs-vs-cats)  
- Eğitim verisi: **20.000 görüntü**  
- Doğrulama verisi: **5.000 görüntü**  
- İki sınıf:  
  - **Cat (Kedi)**  
  - **Dog (Köpek)**  

## Kullanılan Yöntemler  

### Veri Ön İşleme  
- Görseller **150x150** boyutuna getirildi.  
- Piksel değerleri **normalize** edildi.  
- **Data Augmentation**: rotation, flip, zoom gibi yöntemlerle veri çeşitliliği artırıldı.  

### Modelleme (CNN)  
- 3–4 adet **Conv2D + MaxPooling** katmanı  
- Dense katman + **Dropout (overfitting’i azaltmak için)**  
- Aktivasyon: **ReLU**, Çıkış: **Sigmoid**  
- Kayıp fonksiyonu: **Binary Crossentropy**  
- Optimizasyon: **Adam, RMSprop denemeleri**  

### Denemeler ve Hiperparametre Optimizasyonu  
- Filtre sayıları: 32, 64, 128, 256  
- Kernel boyutları: 3x3, 5x5  
- Batch size: 32, 64  
- Learning rate: 1e-2, 1e-3, 1e-4  

### Model Değerlendirme  
- Accuracy & Loss grafiklerinin analizi  
- **Confusion Matrix** ve **Classification Report**  
- **Grad-CAM** ile modelin dikkat ettiği bölgelerin görselleştirilmesi  

## Elde Edilen Sonuçlar  
- Eğitim doğruluğu: **%67**  
- Doğrulama doğruluğu: **%70**  
- Precision: **%65**  
- Recall: **%67**  
- F1-Score: **%66**  
- Grad-CAM çıktıları modelin hayvanların yüz bölgelerine odaklandığını göstermektedir.  

## Örnek Çıktılar  
- Doğru tahmin edilen örnekler  
- Yanlış tahmin edilen örnekler  
- Grad-CAM görselleri → Modelin dikkat ettiği bölgeler  

## Gelecek Çalışmalar  
- **Transfer Learning (VGG16, ResNet, EfficientNet)** ile geliştirme  
- **Batch Normalization ve L2 Regularization** ekleme  
- Daha uzun epoch ile eğitim  
- GPU hızlandırmalı derinlemesine deneyler  

## Kaggle Notebook  
Projenin detaylı kod ve çıktılarına buradan ulaşabilirsiniz:  
[Kaggle Notebook Linki](https://www.kaggle.com/code/fatmazglalkan/akbank-bootcamp)  


