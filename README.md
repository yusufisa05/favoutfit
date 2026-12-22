# Fav Outfit — Django E-Ticaret Platformu

**Fav Outfit**, Django 6 ile geliştirilmiş, modern ve minimalist monokrom tasarıma sahip bir giyim ve aksesuar e-ticaret web uygulamasıdır.

---

## Ekran Görüntüleri

### Ana Sayfa ve Kategoriler
![Ana Sayfa ve Kategoriler](docs/screenshots/homepage.png)

### Yeni Favoriler (Ürün Vitrini)
![Yeni Favoriler](docs/screenshots/featured-products.png)

### Ürün Detay Sayfası
![Ürün Detay Sayfası](docs/screenshots/product-detail.png)

---

## Özellikler

- **Ürün ve Kategori Yönetimi (`products`)**:
  - Hiyerarşik üst/alt kategori yapısı (`Category` — `parent` ilişkisi, dropdown navbar desteği).
  - Ürün galerisi (`ProductImage`), stok takibi ve ürün/kategori bazlı beden rehberi (`size_guide`).
  - Admin panelinden yönetilebilen görsel veya videolu **Hero Banner** ve çoklu buton desteği (`HeroBanner`, `BannerButton`).
  - Ürün arama (`/arama/`) ve kategori bazlı filtreleme (`/kategori/<slug>/`).
  - Kullanıcıya özel favori listesi ve favori ekleme/çıkarma (`Favorite`).
- **Sepet Yönetimi (`cart`)**:
  - Kullanıcı bazlı sepet (`Cart`, `CartItem`), beden seçimi (`size`), adet artırma/azaltma ve ürün silme.
- **Sipariş Süreci (`orders`)**:
  - Teslimat bilgileri formu ile sipariş oluşturma (`/siparis/odeme/`), sipariş geçmişi (`/siparis/gecmis/`) ve sipariş detay ekranı (`/siparis/detay/<id>/`).
  - Sipariş durum takibi (`Beklemede`, `Hazırlanıyor`, `Kargoya Verildi`, `Tamamlandı`, `İptal Edildi`).
- **Üyelik Sistemi (`users`)**:
  - Kullanıcı kayıt, giriş ve çıkış işlemleri (`/uyelik/kaydol/`, `/uyelik/giris/`, `/uyelik/cikis/`).

---

## Proje Yapısı

```text
favoutfit/
├── core/               # Django ayarları, ana URL yönlendirmeleri, WSGI/ASGI
├── products/           # Ürün, kategori, galeri, favori ve hero banner uygulaması
├── cart/               # Alışveriş sepeti uygulaması
├── orders/             # Sipariş oluşturma ve geçmiş uygulaması
├── users/              # Kullanıcı kayıt, giriş ve çıkış uygulaması
├── templates/          # HTML şablonları (header, footer, ürünler, sepet, sipariş, üyelik)
├── static/             # CSS (fav.css) ve statik varlıklar
├── media/              # Yüklenen ürün, kategori ve banner görselleri/videoları
├── docs/screenshots/   # README ekran görüntüleri
└── manage.py
```

---

## Kullanılan Teknolojiler

- **Backend**: Python 3, Django 6.0
- **Veritabanı**: SQLite (`db.sqlite3`)
- **Frontend**: HTML5, CSS3 (`static/fav.css`), JavaScript

---

## Kurulum ve Çalıştırma

```bash
git clone https://github.com/yusufisa05/favoutfit.git
cd favoutfit

# Sanal ortam oluşturma ve aktifleştirme (Windows PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Django kurulumu
pip install django pillow

# Veritabanı migration'larını uygulama
python manage.py migrate

# Geliştirme sunucusunu başlatma
python manage.py runserver
```

Tarayıcıda `http://127.0.0.1:8000/` adresini açarak uygulamayı görüntüleyebilirsiniz. Admin paneli için `python manage.py createsuperuser` komutu ile yönetici hesabı oluşturabilirsiniz.

---

## Başlıca URL'ler

| Yol | Açıklama |
| :--- | :--- |
| `/` | Ana sayfa |
| `/kategori/<slug>/` | Kategoriye göre ürün listeleme |
| `/arama/` | Ürün arama |
| `/urun/<id>/` | Ürün detay sayfası |
| `/favorilerim/` | Favori ürünler listesi |
| `/sepet/` | Alışveriş sepeti |
| `/siparis/odeme/` | Sipariş tamamlama / ödeme |
| `/siparis/gecmis/` | Sipariş geçmişi |
| `/uyelik/giris/` | Kullanıcı girişi |
| `/uyelik/kaydol/` | Yeni kullanıcı kaydı |
| `/admin/` | Django yönetim paneli |
