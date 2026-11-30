<div align="center">
  <img src="assets/favicon.svg" width="64" alt="Turan CP mark">
  <h1>TURAN CP</h1>
  <p><strong>Hosting infrastructure, under control.</strong></p>
  <p>A modular, open-source hosting control panel project for modern Linux infrastructure.</p>
  <p>
    <a href="https://github.com/byrecep77/turan-cp">Repository</a> ·
    <a href="https://byrecep77.github.io/turan-cp/">Live website</a> ·
    <a href="ROADMAP.md">Roadmap</a> ·
    <a href="CONTRIBUTING.md">Contributing</a>
  </p>
  <p>
    <img alt="License" src="https://img.shields.io/badge/license-MIT-red.svg">
    <img alt="Status" src="https://img.shields.io/badge/status-early%20development-orange.svg">
    <img alt="PHP" src="https://img.shields.io/badge/PHP-8.4%2B-777BB4.svg">
  </p>
</div>

---

## 🇬🇧 English

Turan CP aims to provide a modern, modular control plane for hosting infrastructure. The project is in **early development**; features shown on the promotional website and roadmap are planned unless implemented and tested in this repository.

### Project principles

- Modular monolith with explicit architecture boundaries
- PHP 8.4+ and PDO-based persistence layer
- Nginx and OpenLiteSpeed through separate server adapters
- Security-first design: least privilege, RBAC, MFA and audit events
- REST API and an extensible module contract
- Turkish and English localization

### Project website

The responsive bilingual GitHub Pages website is available in this repository. Enable it in **Settings → Pages → Deploy from a branch → `main` → `/ (root)`**.

Before publishing, replace `byrecep77` in `index.html`, `README.md` and the page links with your GitHub username or organization.

### Local preview

Open `index.html` in a browser, or run a local static server:

```bash
php -S localhost:8080
```

Then visit `http://localhost:8080`.

### Important

This repository is a development scaffold, not a production-ready hosting control panel. Do not connect it to production servers or expose unfinished privileged operations to the public internet.

## 🇹🇷 Türkçe

Turan CP, hosting altyapılarının yönetimi için modern ve modüler bir kontrol paneli geliştirme projesidir. Proje **erken geliştirme aşamasındadır**. Tanıtım sayfasında ve yol haritasında gösterilen özellikler, bu depoda geliştirilip test edilmedikçe planlanan özelliklerdir.

### Proje ilkeleri

- Açık mimari sınırlarına sahip modüler monolit
- PHP 8.4+ ve PDO tabanlı veri erişim katmanı
- Ayrı Nginx ve OpenLiteSpeed sunucu adaptörleri
- En az ayrıcalık, RBAC, MFA ve denetim kayıtlarıyla güvenlik odaklı tasarım
- REST API ve genişletilebilir modül sözleşmesi
- Türkçe ve İngilizce dil desteği

### GitHub Pages yayını

Bu depodaki duyarlı ve iki dilli tanıtım sitesini yayınlamak için **Settings → Pages → Deploy from a branch → `main` → `/ (root)`** yolunu izleyin.

Yayınlamadan önce `index.html`, `README.md` ve sayfa bağlantılarındaki `byrecep77` alanlarını GitHub kullanıcı adınız veya organizasyonunuzla değiştirin.

### Yerel önizleme

`index.html` dosyasını tarayıcıda açabilir veya aşağıdaki komutla yerel sunucu başlatabilirsiniz:

```bash
php -S localhost:8080
```

Ardından `http://localhost:8080` adresini ziyaret edin.

### Önemli

Bu depo bir geliştirme başlangıç iskeletidir; üretime hazır bir hosting kontrol paneli değildir. Tamamlanmamış ayrıcalıklı işlemleri üretim sunucularına bağlamayın veya internete açık hâle getirmeyin.

---

## License

The source files in this repository are provided under the MIT License. See [LICENSE](LICENSE). Separately distributed commercial extensions may have their own terms and must be clearly identified.
