# 📖 Sevgili Günlük - Sosyal Günlük & Yazma Turnuvası Platformu

Sevgili Günlük, kullanıcıların hem kişisel günlüklerini tutabildiği (gizli) hem de diğer kullanıcılarla paylaşarak etkileşime girebildiği (açık), haftalık yazma turnuvaları ve çeşitli ödüllerle zenginleştirilmiş modern bir **MERN Stack** (MongoDB, Express, React, Node.js) web uygulamasıdır.

Bu platform, yazma alışkanlığı kazanmak isteyen kullanıcıları oyunlaştırma (gamification) elementleri, takipçi sistemleri ve kitap ödüllü turnuvalarla motive etmeyi amaçlar.

---

## 🚀 Özellikler

### 🔒 Günlük Yönetimi & Gizlilik
*   **Gizli Günlükler:** Sadece sizin okuyabileceğiniz, tamamen kişisel ve şifrelenmiş günlük yazıları oluşturun.
*   **Açık Günlükler:** Toplulukla paylaşmak istediğiniz yazılarınızı herkese açık olarak yayınlayın.
*   **Zengin Editör Desteği:** Görsel yükleme (Multer entegrasyonu) desteği ile anılarınızı fotoğraflarla taçlandırın.

### 🏆 Oyunlaştırma & Haftalık Turnuvalar
*   **Yazma Turnuvaları:** Belirli tarih aralıklarında düzenlenen aktif yazma mücadeleleri.
*   **Puanlama Sistemi:** Yazılarınızın aldığı beğeniler ve etkileşimlere göre haftalık (`weeklyPoints`) ve toplam (`totalPoints`) puanlar kazanın.
*   **Liderlik Tablosu (Top Users):** Platformun en aktif ve popüler yazarlarını anlık olarak listeleyen liderlik tablosu.
*   **Rozet Sistemi:** Başarılarınıza göre profilinizde sergilenen özel rozetler (Altın, Gümüş, Bronz).
*   **Ödül Sistemi:** Turnuva galiplerine gönderilmek üzere admin tarafından belirlenen kitap/fiziksel ödül tanımlamaları.

### 👥 Sosyal Etkileşim
*   **Takip Sistemi:** Diğer yazarları takip edin, takipçiler kazanın ve onların herkese açık paylaşımlarından haberdar olun.
*   **Yorum ve Beğeni:** Herkese açık günlük yazılarına yorum yapın ve beğeni/puan bırakın.
*   **Canlı Bildirimler:** Yeni bir takipçi kazandığınızda, yazınıza yorum yapıldığında ya da ödül kazandığınızda anında haberdar olun.

### 🛡️ Admin & Moderasyon Kontrolü
*   **Raporlama Sistemi:** Uygunsuz içerikleri bildirin, yöneticiler tarafından incelenmesini sağlayın.
*   **Admin Paneli:** Kullanıcı yetkilendirmesi (`isAdmin`), içerik moderasyonu, turnuva ayarları ve ödül gönderim takibi.
*   **KVKK Uyumluluğu:** Türkiye Kişisel Verilerin Korunması Kanunu'na uygun aydınlatma metinleri ve onay süreçleri.

### 🔍 Arama Motoru Optimizasyonu (SEO) & Sosyal Paylaşım
*   **Dinamik Open Graph Enjeksiyonu:** Node.js backend seviyesinde, paylaşılan günlük yazısı linkleri için (`/post/:id`) meta etiketlerini dinamik olarak tarayıcılara/botlara enjekte eder. Böylece WhatsApp, Twitter veya Facebook üzerinde paylaşılan linklerde doğru başlık ve açıklama görünür.
*   **Sitemap Desteği:** Arama motorlarının siteyi kolayca taraması için otomatik sitemap üretimi.

---

## 🛠️ Kullanılan Teknolojiler

### Frontend (İstemci)
*   **React 19** - Modern bileşen tabanlı kullanıcı arayüzü.
*   **React Router DOM v7** - Single Page Application (SPA) yönlendirmesi.
*   **Axios** - Sunucu ile asenkron API iletişimi.
*   **React Icons** - Arayüz için modern vektörel ikon setleri.
*   **React Helmet Async** - Dinamik sayfa başlığı ve SEO yönetimi.
*   **Vanilla CSS3** - Modern, duyarlı (responsive) ve performansı yüksek özel arayüz tasarımları.

### Backend (Sunucu)
*   **Node.js & Express.js** - Hızlı ve ölçeklenebilir RESTful API mimarisi.
*   **MongoDB & Mongoose** - Esnek NoSQL veritabanı ve veri modelleme şemaları.
*   **JSON Web Token (JWT)** - Güvenli kullanıcı oturumu ve kimlik doğrulama.
*   **Bcryptjs** - Şifrelerin güvenli bir şekilde hash'lenerek saklanması.
*   **Multer** - Profil resmi ve günlük görselleri için dosya yükleme yönetimi.
*   **Sitemap** - SEO uyumlu site haritası üreticisi.


## 🌐 Buradan İnceleyebilrisiniz 
Projeyi doğrudan incelemek ve kullanmak için canlı yayındaki web sitemizi ziyaret edebilirsiniz:

👉 **[sevgiligunluk.tr](https://sevgiligunluk.tr/)**

---

*Sevgili Günlük projesi ile yazma alışkanlığı kazanın, düşüncelerinizi güvenle saklayın veya toplulukla paylaşarak harika kitaplar kazanın!* ✍️📚
