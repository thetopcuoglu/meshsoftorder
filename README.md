# MeshSoft Order

Ürün sipariş takip uygulaması - Firebase Firestore ve Storage ile çalışan modern web uygulaması.

## Özellikler

- 📦 Ürün yönetimi
- 🏭 Üretim aşamaları takibi (Kumaş, Kesim, Baskı, Dikim, Ütü, Teslim)
- 📸 Ürün görseli yükleme
- 📄 PDF rapor oluşturma
- 📱 Mobil optimizasyonu
- 🔄 Real-time veri senkronizasyonu (Firebase)

## Teknolojiler

- HTML5, CSS3, JavaScript
- Firebase Firestore
- Firebase Storage
- pdfmake (PDF oluşturma)
- Flatpickr (Tarih seçici)

## Kurulum

1. Firebase projesi oluştur
2. Firestore ve Storage kurallarını yapılandır
3. `index.html` dosyasını bir web sunucusunda çalıştır

## Firebase Kuralları

### Firestore Rules
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

### Storage Rules
```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read, write: if true;
    }
  }
}
```

