<p align="center">
  <img src="icons/128.png" width="112" alt="Social Media Downloader logo">
</p>

<h1 align="center">Social Media Downloader</h1>

<p align="center">
  Save the Instagram and TikTok content you've recently viewed, with one click.<br>
  Stories, posts, reels, albums and videos, straight from a small popup.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/yavuzmeteafsar/social-media-downloader?label=release&color=444c56" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Chrome-Manifest%20V3-444c56" alt="Manifest V3">
  <img src="https://img.shields.io/badge/runs-locally-444c56" alt="Runs locally">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-444c56" alt="MIT license"></a>
</p>

<p align="center">
  <b>English</b> · <a href="#türkçe">Türkçe</a>
</p>

<p align="center">
  <img src="docs/en-main.png" width="720" alt="Social Media Downloader popup with the Instagram and TikTok tabs">
</p>

## Features

- **One popup, two platforms:** switch between Instagram and TikTok
- **Your last 3 viewed items** appear with thumbnails, so you can see exactly what you're downloading
- **Instagram:** stories, highlights, feed posts, reels and multi-item albums (every item in an album is saved)
- **TikTok:** videos in the For You feed and on video pages (highest available quality, with audio), plus photo posts
- **No extra network requests:** it only reads data the page has already loaded, so it doesn't hit Instagram or TikTok APIs on its own
- **No server, no tracking, no accounts:** everything runs locally in your browser
- **Respects content protection:** encrypted or DRM-protected files are never downloaded; such items show a 🔒 badge in the popup
- **English and Turkish interface**

## Screenshots

Protected content is refused, and the popup tells you what to do when there's nothing to save yet.

<p align="center">
  <img src="docs/en-states.png" width="900" alt="Protected content refused, nothing viewed yet, and no open tab states">
</p>

## Installation

1. Download the latest `.zip` from [Releases](../../releases/latest) and extract it (or clone this repo).
2. Open `chrome://extensions` in Chrome.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and select the extracted folder.
5. Pin the extension from the puzzle icon in the toolbar for quick access.

If Instagram or TikTok was already open, reload those tabs once.

## Usage

1. Browse Instagram or TikTok as usual: open a story, scroll your feed, watch a video.
2. Click the extension icon.
3. Pick the platform, then click the thumbnail you want to download.

Files are saved to your Downloads folder as `username_date_id.ext`.

## How it works

Instagram and TikTok send the media URLs to the page as JSON when you browse. The extension listens to those responses (and to the data embedded in the page) inside the page context, keeps track of which item is currently on screen, and downloads the original file directly from the CDN when you click it.

| File | Role |
| --- | --- |
| `core.js` | Shared logic: response capture, recently-viewed list, thumbnails, downloads |
| `ig.js` | Instagram data parsing and on-screen item detection |
| `tt.js` | TikTok data parsing and on-screen item detection |
| `bridge.js` | Connects the popup to the page |
| `popup.html` / `popup.js` | The popup UI |

## Troubleshooting

- **"Tab not ready":** reload the Instagram/TikTok tab.
- **Nothing shows up:** open a piece of content first, then reopen the popup.
- **🔒 badge or "protected content" error:** the file is encrypted or DRM-protected, so the extension won't download it. This is intentional.
- **It stopped working:** Instagram and TikTok change their sites often. Please open an issue and include the browser console output.

## Disclaimer

This is **not an official Meta or TikTok product**. It is not affiliated with, endorsed by, or connected to Meta Platforms, Inc., Instagram, ByteDance or TikTok. All trademarks belong to their respective owners.

The extension does not bypass encryption, DRM or any access control. If a file turns out to be encrypted or DRM-protected, the download is refused.

It is intended for **personal use** only, such as saving your own content or content you have permission to keep. Respect creators' rights and the platforms' terms of service. You are responsible for how you use this tool.

The usernames and thumbnails in the screenshots are placeholders, not real accounts or content.

## License

[MIT](LICENSE)

---

## Türkçe

<p align="center">
  <img src="docs/tr-main.png" width="720" alt="Instagram ve TikTok sekmeleriyle Social Media Downloader penceresi">
</p>

Instagram ve TikTok'ta **son görüntülediğin** içerikleri (hikâye, post, reel, albüm, video) tek tıkla indirmeni sağlayan hafif bir Chrome eklentisi.

### Özellikler

- **Tek pencere, iki platform:** Instagram ve TikTok arasında geçiş yap
- **Son görüntülenen 3 içerik** küçük resimleriyle listelenir, ne indirdiğini görürsün
- **Instagram:** hikâyeler, öne çıkanlar, akıştaki postlar, reels ve çoklu albümler (albümdeki her medya kaydedilir)
- **TikTok:** For You akışındaki ve video sayfasındaki videolar (sesli, en yüksek kalite) ve fotoğraf postları
- **Ekstra istek yok:** sadece sayfanın zaten yüklediği veriyi okur
- **Sunucu, takip veya hesap yok:** her şey tarayıcında çalışır
- **İçerik korumasına saygı:** şifreli ya da DRM korumalı dosyalar asla indirilmez; bu içerikler popup'ta 🔒 rozetiyle görünür
- **Türkçe ve İngilizce arayüz**

### Ekran görüntüleri

Korumalı içerik reddedilir; kaydedilecek bir şey yoksa eklenti ne yapman gerektiğini söyler.

<p align="center">
  <img src="docs/tr-states.png" width="900" alt="Korumalı içerik reddi, henüz içerik yok ve açık sekme yok durumları">
</p>

### Kurulum

1. [Releases](../../releases/latest) bölümünden son `.zip` dosyasını indirip aç (ya da repoyu klonla).
2. Chrome'da `chrome://extensions` adresine git.
3. Sağ üstten **Geliştirici modu**nu aç.
4. **Paketlenmemiş öğe yükle**'ye bas ve açtığın klasörü seç.
5. Kolay erişim için araç çubuğundaki yapboz ikonundan eklentiyi sabitle.

Instagram veya TikTok zaten açıksa o sekmeleri bir kez yenile.

### Kullanım

1. Instagram veya TikTok'ta normal gez: hikâye aç, akışı kaydır, video izle.
2. Eklenti ikonuna tıkla.
3. Platformu seç ve indirmek istediğin küçük resme tıkla.

Dosyalar İndirilenler klasörüne `kullanıcı_tarih_id.uzantı` adıyla kaydedilir.

### Nasıl çalışır

Instagram ve TikTok, sen gezinirken medya adreslerini sayfaya JSON olarak gönderir. Eklenti bu yanıtları (ve sayfaya gömülü veriyi) sayfanın içinde dinler, ekranda hangi içeriğin olduğunu takip eder ve tıkladığında orijinal dosyayı doğrudan CDN'den indirir. Dosyaların görevleri için yukarıdaki tabloya bakabilirsin.

### Sorun giderme

- **"Sekme hazır değil":** Instagram/TikTok sekmesini yenile.
- **Hiçbir şey görünmüyor:** önce bir içerik aç, sonra eklentiyi tekrar aç.
- **🔒 rozeti veya "korumalı içerik" hatası:** dosya şifreli ya da DRM korumalı olduğu için eklenti onu indirmez. Bu bilinçli bir tercih.
- **Çalışmayı bıraktı:** Instagram ve TikTok sitelerini sık değiştirir. Tarayıcı konsolundaki çıktıyla birlikte bir issue aç.

### Sorumluluk reddi

Bu **resmi bir Meta veya TikTok ürünü değildir**. Meta Platforms, Inc., Instagram, ByteDance veya TikTok ile bağlantılı değildir ve bu şirketler tarafından desteklenmez. Tüm markalar sahiplerine aittir.

Eklenti şifrelemeyi, DRM'i veya herhangi bir erişim kontrolünü aşmaz. Bir dosyanın şifreli ya da DRM korumalı olduğu anlaşılırsa indirme reddedilir.

Yalnızca **kişisel kullanım** içindir: kendi içeriğini ya da saklama iznin olan içerikleri kaydetmek gibi. İçerik üreticilerinin haklarına ve platformların kullanım şartlarına saygı göster. Aracı nasıl kullandığından sen sorumlusun.

Ekran görüntülerindeki kullanıcı adları ve küçük resimler temsilidir; gerçek hesaplara veya içeriklere ait değildir.
