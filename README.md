# Portfolio

Saf HTML + CSS + JS ile yapılmış kişisel portfolyo sitesi. GitHub Pages üzerinden yayınlanır.

## Yerel Önizleme

Herhangi bir build adımı yok. İki seçenek:

1. `index.html` dosyasını tarayıcıda doğrudan açın.
2. Basit bir yerel sunucu çalıştırın:

```bash
# Python 3
python -m http.server 8000

# veya Node.js
npx serve .
```

Ardından `http://localhost:8000` adresine gidin.

## GitHub Pages ile Yayınlama

1. GitHub'da **`portfolio`** adında yeni bir public repo oluşturun (README/gitignore eklemeden).
2. Bu klasörde terminal açın ve aşağıdaki komutları çalıştırın (`KULLANICI_ADI` yerine GitHub kullanıcı adınızı yazın):

```bash
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/KULLANICI_ADI/portfolio.git
git push -u origin main
```

3. GitHub'da repo sayfasına gidin → **Settings** → **Pages**.
4. **Source** altında `Deploy from a branch` seçin.
5. **Branch** olarak `main` ve klasör olarak `/ (root)` seçip **Save** deyin.
6. 1-2 dakika bekleyin, site şu adreste yayında olacak:

```
https://KULLANICI_ADI.github.io/portfolio/
```

## Kişiselleştirme

- **İsim / unvan / hero metni:** `index.html` → `#hero`
- **Hakkımda metni:** `index.html` → `#hakkimda`
- **Yetenekler listesi:** `index.html` → `#yetenekler` içindeki `<ul class="tags">`
- **Projeler:** `index.html` → `#projeler` (her kart bir `<article class="project">`)
- **Deneyim/Eğitim:** `index.html` → `#deneyim` timeline
- **İletişim linkleri:** `index.html` → `#iletisim` (email, GitHub, LinkedIn, Twitter)
- **Renkler:** `styles.css` en üstteki `:root` değişkenleri (`--accent` ana vurgu rengidir)
- **Favicon baş harfleri:** `assets/favicon.svg` içindeki `AS` metni
- **Sayfa başlığı / meta:** `index.html` `<head>` bölümü

## Dosya Yapısı

```
portfolio/
├── index.html
├── styles.css
├── script.js
├── assets/
│   └── favicon.svg
├── .nojekyll
└── README.md
```
