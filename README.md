# Get4Games Creator Studio

**Get4Games Creator Studio**, `get4games.com` üzerinden haber içeriklerini ve görsellerini otomatik çekerek yapay zeka destekli başlık ve gerçek haber özetleriyle **Minimalist, Teknoloji, Oyun & E-Spor, Modern Bento ve Dergi** mimarilerinde **Sosyal Medya Postları (Tekli & 4 Slayt Carousel)** ile **Sesli & Animasyonlu Reels Videoları** üreten, tamamen istemci tarafında (client-side) çalışan web uygulamasıdır.

> **Önemli Mimari Not:** Bu proje `get4games.com` ana sunucusuna, WordPress çekirdeğine veya harici bir backend sunucusuna kurulmaz. Tüm kodlar bağımsız olarak `get4games-creator-studio` GitHub deposunda tutulur ve tarayıcı üzerinde çalışır.

---

## Öne Çıkan Özellikler

1. **Otomatik Get4Games Haber & Görsel Aktarımı**
   - `https://get4games.com/wp-json/wp/v2/posts?_embed` uç noktasına bağlanarak son haberleri, öne çıkan görselleri ve makale içi görselleri otomatik ayrıştırır.
   - Çok katmanlı CORS görsel köprüsü sayesinde dış sunuculardan gelen görseller doğrudan **Post** ve **Reels** tuvaline işlenir; API erişimi engellenirse **RSS XML** veya **WP JSON** dosyası içe aktarmaya olanak tanır.
2. **Yapay Zeka Destekli Başlık & Gerçek Haber Özeti (Yalnızca Metin Odaklı)**
   - Haberin tamamını analiz ederek her şablonun kendi mimarisine sığan manşet, 2 tam cümlelik gerçek haber özeti ve hashtag'li paylaşım açıklaması oluşturur.
   - İsteğe bağlı Gemini API anahtarı yalnızca kullanıcının kendi tarayıcısında (`localStorage`) saklanır; anahtar girilmediğinde yerleşik **Türkçe Çıkarımsal Özet Motoru** otomatik çalışır.
3. **24 Benzersiz Tasarım Mimarisine Sahip Post & Carousel Stüdyosu**
   - **Minimalist (6 Tasarım):** *Minimalist Beyaz, İsviçre Izgara (Swiss), Modern Bento Kutuları, Galeri Paspartu, Üst Manşet / Alt Görsel, Buzlu Cam Kart*.
   - **Teknoloji (6 Tasarım):** *CAD Blueprint Şema, Geliştirici Terminali, Donanım & FPS Analizi, Yama & Sürüm Notu, El Konsolu Ekranı, Hızlı Özet (TL;DR)*.
   - **Oyun & E-Spor (6 Tasarım):** *E-Spor Turnuva HUD, RPG Koleksiyon Kartı, Retro Arcade 80s, İnceleme Puan Kadranı, Mağaza İndirim Etiketi, Yılın Oyunu Prestij*.
   - **Modern & Dergi (6 Tasarım):** *Modern Editoryal, Dergi Kapağı (Masthead), Asimetrik Dergi Yayını, Sinema 21:9 Afişi, TV Flaş Haber Alt Bant, 4 Slayt Oto-Carousel*.
4. **12 Farklı Mimariye Sahip Sesli & Animasyonlu Reels Video Stüdyosu**
   - *Çerçeveli & Blur, Minimalist Beyaz, Modern Bento Kutuları, Tech Blueprint CAD, E-Spor & Gaming HUD, Üst Manşet / Alt Görsel, Sinema 21:9 Afişi, Retro Arcade 80s, RPG Prestij Kartı, TV Flaş Haber Yayını, Buzlu Cam Vitrin, İkili Bölünmüş Sahne*.
   - **WebCodecs MP4 (H.264 + AAC)** ve **WebM** formatlarında bilgisayara indirilebilir.
5. **Yerel Depolama (IndexedDB) & Tek Tıkla GitHub Repo (.ZIP)**
   - Üst menüdeki **GitHub Repo (.ZIP)** butonu ile `.gitignore`, `.nojekyll`, `.github/workflows/deploy.yml`, `README.md` ve `index.html` dosyalarını içeren tam depo yapısını tek tıkla indirebilirsiniz.

---

## Kurulum ve Çalıştırma Talimatları

### 1. Yerel Bilgisayarda Çalıştırma
```bash
git clone https://github.com/<kullanici-adiniz>/get4games-creator-studio.git
cd get4games-creator-studio
npx serve .
```
Ardından tarayıcıda `http://localhost:3000` adresini açın.

### 2. GitHub Pages Üzerinde Yayınlama
1. Dosyaları `get4games-creator-studio` adlı GitHub deposunun `main` dalına yükleyin.
2. **Settings → Pages → Build and deployment** bölümünden **Source: GitHub Actions** seçeneğini aktif edin.
3. Dahil edilen `.github/workflows/deploy.yml` iş akışı siteyi otomatik olarak HTTPS üzerinden yayınlayacaktır.

---

## Güvenlik ve Tarayıcı Sınırlamaları
- **API Güvenliği:** Depo içerisinde hiçbir Gemini API anahtarı, şifre veya özel anahtar bulunmaz.
- **MP4 Kodlayıcı Desteği:** Donanım hızlandırmalı MP4 çıktısı için tarayıcının `VideoEncoder` (WebCodecs) API'sini desteklemesi gerekir (Chrome, Edge, Opera). Desteklemeyen tarayıcılarda uygulama kullanıcıyı bilgilendirir ve **Sesli WebM** çıktısını sunar.
