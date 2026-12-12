# 🎨 Kişisel Anlık Sanat & Müzik Galerisi

Gezilen müzelerden, sergilerden ve günlük hayattan yakalanan estetik anların; seçilen şarkılar ve kişisel notlarla birlikte **anlık olarak** paylaşılabildiği, mobil öncelikli bir Progressive Web App (PWA) projesi.

## ✨ Özellikler

- **Anlık Senkronizasyon (Realtime):** Yüklenen her fotoğraf, not ve yorum sayfayı yenilemeye gerek kalmadan karşı tarafın ekranına eşzamanlı olarak düşer.
- **Entegre Müzik Oynatıcı:** Kartlara eklenen Spotify ve YouTube bağlantıları otomatik olarak ayrıştırılır ve doğrudan kart içinde oynatılabilir.
- **Kart Bazlı Sohbet & Yorumlar:** Her eserin veya fotoğrafın altında anlık mesajlaşmaya olanak tanıyan yorum akışı yer alır.
- **Otomatik Görsel Optimizasyonu:** Telefondan seçilen yüksek çözünürlüklü fotoğraflar yükleme öncesinde tarayıcı tarafında (`HTML5 Canvas`) otomatik sıkıştırılarak mobil bağlantıda bile hızlı yüklenir.
- **Mobil Uygulama Deneyimi (PWA):** `manifest.json` desteği sayesinde Chrome üzerinden **"Ana Ekrana Ekle"** seçeneğiyle tam ekran bir mobil uygulama gibi kullanılabilir.

## 🛠️ Kullanılan Teknolojiler

- **Arayüz:** HTML5, CSS3, Vanilla JavaScript
- **Veritabanı & Depolama:** Supabase (PostgreSQL, Storage, Realtime)
- **Yayınlama:** GitHub Pages

## 🚀 Kurulum ve Yapılandırma

1. **Supabase Altyapısı:**
   - Ücretsiz bir Supabase projesi oluşturun.
   - Veritabanında `posts` ve `comments` tablolarını oluşturup **Realtime** özelliğini aktif edin.
   - Storage sekmesinde `gallery` adında herkese açık (`Public`) bir bucket oluşturun.
2. **Bağlantı Anahtarları:**
   - `index.html` dosyasındaki `SUPABASE_URL` ve `SUPABASE_KEY` alanlarına kendi proje bilgilerinizi ekleyin.
3. **Yayınlama:**
   - `index.html` ve `manifest.json` dosyalarını GitHub deposunun ana dizinine yükleyin.
   - **Settings > Pages** menüsünden `main` dalını seçerek projeyi canlıya alın.

## 📱 Telefona Ekleme

1. Canlı bağlantıyı telefonda **Google Chrome** ile açın.
2. Sağ üst köşedeki menüden (`⋮`) **Ana Ekrana Ekle** seçeneğine dokunun.
3. Oluşan uygulama ikonu üzerinden tam ekran modunda kullanmaya başlayabilirsiniz.
4.
