# Okumino kitap patikaları

Okumino için etkileşimli okuma patikaları. **https://content.okumino.app** adresinde (ve GitHub Pages'te) yayınlanır, Talent14 CTF adımlarının içinde açılır.

- `/` : kitap listesi (`index.html`)
- `/<kitap>/` : kitabın adım listesi (`<kitap>/index.html`)
- `/<kitap>/step_NN.html` : her adım ayrı bir sayfa

Kitaplar:
- `kus_mu_top_mu/step_01.html` … `step_18.html`: "Kuş mu, Top mu?" (2. sınıf).

Adım dosyaları `aila_ekosistemi/okumino/patika_okumino/<kitap>/` altından üretilir (üreticiler `_uretim/` içinde); burada elle düzenlenmez.

## Katalog (kitaplar ve adım listeleri)

`index.html` ve `<kitap>/index.html` üretilir, elle düzenlenmez:

```bash
python3 araclar/katalog.py
```

- Kitap bilgileri `kitaplar.json` içindedir (klasör, başlık, sınıf, isteğe bağlı seviye, kapak, özet).
- Adım başlıkları adım dosyalarının `<title>` etiketinden okunur ("Adım N · Başlık · Kitap"); adım görseli `<kitap>/img/sNN.webp` (yoksa kapak).
- **Yeni kitap:** klasörünü kopyala, `kitaplar.json`'a bir kayıt ekle, `python3 araclar/katalog.py` çalıştır, commit + push.

## Yayın · Coolify (content.okumino.app)

Coolify `Dockerfile` ile derler: `araclar/katalog.py` çalışır, araç ve kaynak dosyalar silinir, site nginx ile sunulur.

| Ayar | Değer |
|---|---|
| Kaynak | Public Repository · `https://github.com/talent14-edu/okumino-patika` · `main` |
| Build Pack | **Dockerfile** (Nixpacks değil) · Dockerfile: `/Dockerfile` · Base Directory: `/` |
| Ports Exposes | `80` |
| Domain | `https://content.okumino.app` (DNS'te `content` için A kaydı → Coolify sunucusunun IP'si) |

Yerelde deneme:

```bash
docker build -t okumino-patika . && docker run --rm -p 8080:80 okumino-patika   # http://127.0.0.1:8080/
```

Arama motorlarına kapalıdır (`robots.txt` + `noindex`): adım sayfalarında CTF kodları bulunur.
