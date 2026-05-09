# ShopSphere API - Modern E-Ticaret Backend & Frontend

Bu proje, 3. sınıf staj başvuruları için kurumsal standartlarda geliştirilmiş, tam kapsamlı bir mini e-ticaret platformudur. N-Tier (Katmanlı) Mimari prensipleriyle geliştirilen backend ve modern, premium tasarımlı frontend bileşenlerinden oluşmaktadır.

## 🚀 Teknolojiler

### Backend
- **ASP.NET Core 8.0 Web API**: Modern ve hızlı API altyapısı.
- **Entity Framework Core**: Code-First yaklaşımı ile SQL Server entegrasyonu.
- **JWT (JSON Web Token)**: Güvenli kimlik doğrulama ve yetkilendirme.
- **BCrypt.Net**: Güçlü parola şifreleme.
- **Generic Repository Pattern**: Esnek ve tekrar kullanılabilir veri erişim katmanı.
- **Global Exception Middleware**: Merkezi hata yönetimi.

### Frontend
- **Modern ES6+ JavaScript**: Modern web standartları.
- **Vanilla CSS3**: Glassmorphism, smooth animations ve responsive tasarım.
- **SPA (Single Page Application)**: Hash-based routing ile akıcı kullanıcı deneyimi.

## 🛠 Mimari Yapı (N-Tier)

- **ShopSphere.Entities**: Domain modelleri (Kullanıcı, Ürün, Kategori, Sepet, Sipariş).
- **ShopSphere.DataAccess**: Veritabanı işlemleri, DbContext ve Repositories.
- **ShopSphere.Business**: İş mantığı, servis katmanı ve veri validasyonu.
- **ShopSphere.WebAPI**: RESTful API uç noktaları ve uygulama ayarları.

## ✨ Öne Çıkan Özellikler

- **Gelişmiş Auth Sistemi**: Kayıt olma, giriş yapma ve JWT tabanlı yetkilendirme.
- **Ürün Yönetimi**: Arama ve kategori filtreleme özellikleri.
- **Sepet Sistemi**: Gerçek zamanlı ürün ekleme, çıkarma ve tutar hesaplama.
- **Sipariş Yönetimi**: Sipariş oluşturma ve geçmiş siparişleri görüntüleme.
- **Rol Bazlı Yetkilendirme**: Admin ve User rolleri ile API güvenliği.
- **Profesyonel Tasarım**: Karanlık mod, cam efektleri (glassmorphism) ve premium tipografi.

## 🖥 Kurulum

1. SQL Server'ın yerel makinenizde çalıştığından emin olun.
2. `ShopSphere.WebAPI/appsettings.json` içerisindeki bağlantı dizesini kontrol edin.
3. Terminalde `dotnet ef database update` komutunu çalıştırarak veritabanını oluşturun.
4. API'yi başlatın (`dotnet run`).
5. `ShopSphere.UI/index.html` dosyasını tarayıcıda açın.

## 📄 Lisans

Bu proje bir portfolyo çalışması olarak hazırlanmıştır.

<img width="1900" height="769" alt="Ekran görüntüsü 2026-05-09 163542" src="https://github.com/user-attachments/assets/4466cc64-d148-4c93-ba06-baef95b85683" />
<img width="1911" height="711" alt="Ekran görüntüsü 2026-05-09 163517" src="https://github.com/user-attachments/assets/97f7eac3-1775-4298-9929-74ac3308d9ee" />
<img width="1889" height="847" alt="image" src="https://github.com/user-attachments/assets/57f97715-1718-4e3f-92a2-b0e80f0a3a20" />
<img width="1909" height="837" alt="Ekran görüntüsü 2026-05-09 163609" src="https://github.com/user-attachments/assets/214a6413-d8cc-47f1-8f79-e9a1242a9c21" />



