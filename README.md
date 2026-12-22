# SkyVoyage: Uçuş Rezervasyon Sistemi

Flask ve Oracle veritabanıyla yazılmış bir uçuş rezervasyon web uygulaması (veritabanı
dersi projesi). Kullanıcı uçuş arar, yolcu bilgisini girer, koltuk ve sınıf seçer,
rezervasyonunu görür, değiştirir ya da iptal eder.

## Özellikler

- Kalkış, varış ve tarihe göre uçuş arama. Veritabanında sonuç yoksa örnek uçuşlar gösterilir.
- Yolcu bilgisi, uçak oturma planından koltuk seçimi, ekonomi ya da business sınıfı.
- Rezervasyon onayı, "Yolculuklarım" listesi, rezervasyon güncelleme (koltuk, fiyat, bagaj)
  ve silme.
- Rezervasyon yönetimi ve rapor sayfası (toplu sorgular).
- Kayıt olma, giriş ve çıkış (Flask oturumu).
- Animasyonlu arayüz: dünya küresi, uçak çizimi ve oturma planı (`static/js`).

## Klasörler

| Yol | Ne |
|---|---|
| `app.py` | Bütün sayfalar ve SQL sorguları (Flask route'ları) |
| `db.py` | Oracle bağlantısı ve sorgu yardımcıları (`query_all`, `query_one`, `execute`) |
| `templates/` | Jinja2 sayfaları: arama, sonuçlar, yolcu, koltuk, onay, yolculuklarım, raporlar, giriş |
| `static/` | CSS, JavaScript ve ortak bileşenler (navbar, footer) |
| `assets/img/` | Görseller |
| `.env.example` | Veritabanı ayarlarının örneği |

Uygulama şu tabloları kullanır: `FLIGHT`, `AIRPLANE`, `BOOKING`, `PASSENGER`,
`ECONOMYCLASS`, `BUSINESSCLASS`, `DICTIONARIES`. Tabloları kuran SQL betiği depoda yok
(`final_sql.sql` boş); şemayı kendi veritabanınızda oluşturmanız gerekir.

`package.json` bir Next.js taslağından kalmıştır; Flask uygulaması onu kullanmaz.

## Kurulum

Gerekenler: Python 3, bir Oracle veritabanı (ör. Oracle XE) ve Oracle Instant Client.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env      # sonra .env içine kendi veritabanı bilgilerinizi yazın
```

`app.py` başındaki `cx_Oracle.init_oracle_client(lib_dir=...)` satırındaki yolu kendi
Instant Client klasörünüzle değiştirin. İsterseniz `FLASK_SECRET_KEY` ortam değişkeniyle
oturum anahtarını da belirleyin.

```bash
python app.py        # ya da: flask --app app run
```

Tarayıcıda `http://127.0.0.1:5000` adresini açın.
