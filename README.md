# DesktopHive

> Simgelerin kovanı. Masaüstü simgelerini şeffaf hücrelerde düzenle.

**DesktopHive**, Linux masaüstünde simgeleri ve klasörleri yarı saydam, yapışkan hizalı hücrelere toplayan hafif bir düzenleyicidir. Windows'taki "Desktop Fences" fikrinin açık kaynak, Wayland/X11 uyumlu karşılığıdır: masaüstünü bölgelere ayırır, klasörlerini canlı pencerelere dönüştürür ve düzenini tek bir arşivle yedekler.

[![Lisans: GPL-3.0](https://img.shields.io/badge/lisans-GPL--3.0-blue.svg)](LICENSE)
[![Flatpak](https://img.shields.io/badge/Flatpak-mevcut%3F-lightgrey)](#kurulum)
[![Sürüm](https://img.shields.io/badge/s%C3%BCr%C3%BCm-0.1.0-orange)](#)

---

## İçindekiler

- [Öne Çıkan Özellikler](#öne-çıkan-özellikler)
- [Ekran Görüntüleri](#ekran-görüntüleri)
- [Kurulum](#kurulum)
- [Kullanım](#kullanım)
- [Klavye Kısayolları](#klavye-kısayolları)
- [Dil Desteği](#dil-desteği)
- [Kaynaktan Derleme](#kaynaktan-derleme)
- [Katkı](#katkı)
- [Lisans](#lisans)

---

## Öne Çıkan Özellikler

| Özellik | Açıklama |
|---|---|
| 🪟 **Yarı Saydam Hücreler & Kişisel Renkler** | Koyu, Açık Buzlu Cam ve Tam Şeffaf temalar; her hücreye ayrı cam tonu (yazı kontrastı otomatik ayarlanır) ve canlı önizlemeli %10–%100 saydamlık kaydırıcısı. |
| 📁 **Klasör Portalları** | Diskindeki herhangi bir gerçek klasörü masaüstünde canlı bir hücre penceresine dönüştürür; eklenen ve silinen dosyalar anında yansır. |
| 🧲 **Yapışkan Hizalama** | Ekran kenarına 12 px yaklaşınca kendiliğinden oturur; diğer hücrelerle 10 px standart boşlukla hizalanır. |
| 🛡️ **Super + D Koruması & Hızlı Gizle** | Super + D veya "Masaüstünü Göster" tetiklendiğinde hücreler kaybolmaz. Masaüstünün boş alanına çift tıklayınca tüm hücreler yumuşak bir geçişle gizlenir/açılır. |
| 🖱️ **Dosya Yöneticisi Sağ Tık Menüleri** | Dosya, klasör, sürücü, Bilgisayarım ve Çöp Kutusu üzerinde **Masaüstü Hücresine Gönder ▸**; boş alanda **Masaüstü Hücreleri ile Düzenle ▸** (Belgeler, Görseller, Müzikler, Videolar, Programlar, Arşivler). |
| 🖼️ **Resim Önizlemeleri & Elle Sıralama** | Resim dosyaları küçük önizlemeyle görünür. Simgeleri hücre içinde sürükleyip elle sıralayabilir, hücreden hücreye taşıyabilirsin. |
| 🔍 **Anında Hızlı Arama** | Bir hücre odaktayken yazmaya başlaman yeterli; simgeler anında filtrelenir (ESC ile kapanır). |
| 💾 **Yedekleme & Güvenli Geri Yükleme** | Tüm düzenini tek bir `.zip` arşiviyle yedekleyip geri yükleyebilir veya tek tıkla tüm simgeleri masaüstüne geri taşıyabilirsin. |
| 🌐 **12 Dil Desteği (Bayraklı & RTL)** | Türkçe, İngilizce, Arapça (RTL), Rusça, İspanyolca, Endonezce, Azerice, Felemenkçe, Fransızca, Portekizce, Japonca ve Urduca (RTL) — kurulumda ve sistem tepsisinde anlık dil seçimi. |

---

## Ekran Görüntüleri

> FILL: `docs/screenshots/` altına yerleştirilecek görseller.

| Masaüstü | Klasör Portalı | Ayarlar |
|---|---|---|
| ![Masaüstü](docs/screenshots/desktop.png) | ![Portal](docs/screenshots/portal.png) | ![Ayarlar](docs/screenshots/settings.png) |

---

## Kurulum

### Flatpak (önerilen)

```bash
flatpak install flathub io.github.<kullanici>.DesktopHive
flatpak run io.github.<kullanici>.DesktopHive
```

> FILL: Flathub başvurusu henüz yapılmadıysa bu bölümü "yakında" olarak güncelle.

### Snap

```bash
sudo snap install desktophive
```

> FILL: Snap paketi yayında mı? Değilse bölümü kaldır.

### Debian / Ubuntu (.deb)

```bash
sudo apt install ./desktophive_<surum>_amd64.deb
```

### Arch Linux (AUR)

```bash
yay -S desktophive
# veya
paru -S desktophive
```

### Kaynaktan

Bkz. [Kaynaktan Derleme](#kaynaktan-derleme).

---

## Kullanım

1. Uygulamayı başlat — sistem tepsisinde bir kovan simgesi belirir.
2. Masaüstünün boş alanına sağ tıkla → **Yeni Hücre**.
3. Hücreyi sürükleyerek konumlandır; kenara 12 px yaklaşınca kendiliğinden oturur.
4. Bir klasörü hücreye sürükle → **Klasör Portalı** olarak bağlanır.
5. Hücre başlığına sağ tıkla → renk, saydamlık, sıralama kuralları.

### Klasör Portalı

Bir klasörü masaüstünde canlı hücre olarak göstermek için:

- Klasörü doğrudan hücreye sürükle, **veya**
- Dosya yöneticisinde sağ tık → **Masaüstü Hücresine Gönder ▸**

Portal, kaynak klasördeki ekleme/silme/değişiklikleri anında yansıtır.

---

## Klavye Kısayolları

| Kısayol | İşlev |
|---|---|
| `Super + D` | Masaüstünü göster (hücreler korunur) |
| Boş alana çift tık | Tüm hücreleri yumuşakça gizle / aç |
| `Ctrl + F` | Odaktaki hücrede hızlı arama |
| `Esc` | Aramayı kapat |
| `Ctrl + Z` / `Ctrl + Y` | Geri al / Yinele |
| `Ctrl + S` | Düzeni yedekle (`.zip`) |

> FILL: Kısayollar Wayland ve X11'de farklı davranabilir; compositor'a göre not ekle.

---

## Dil Desteği

Arayüz 12 dilde sunulur: Türkçe, İngilizce, Arapça (RTL), Rusça, İspanyolca, Endonezce, Azerice, Felemenkçe, Fransızca, Portekizce, Japonca, Urduca (RTL).

Dil, kurulum sihirbazında ve sistem tepsisi menüsünden anlık olarak değiştirilebilir. Arapça ve Urduca için arayüz sağdan sola (RTL) düzenlenir.

Çeviri katkısı için `po/` dizinine bak; yeni dil eklemek için `po/<dil>.po` dosyası oluşturup `meson.build` içindeki `linguas` listesine eklemen yeterli.

---

## Kaynaktan Derleme

### Gereksinimler

- GTK 4.12+ ve Libadwaita 1.4+
- `meson` ≥ 1.0, `ninja`
- `blueprint-compiler` (UI dosyaları için)
- `gettext` (çeviriler için)
- `libarchive` (`.zip` yedekleme için)

### Adımlar

```bash
git clone https://github.com/<kullanici>/desktophive.git
cd desktophive
meson setup build --prefix=/usr/local
meson compile -C build
sudo meson install -C build
```

Geliştirme modunda çalıştırmak için:

```bash
meson setup build --prefix=$HOME/.local
meson compile -C build
meson install -C build
desktophive
```

### Flatpak (geliştirme)

```bash
flatpak-builder --user --install --force-clean build-flatpak \
  io.github.<kullanici>.DesktopHive.yml
flatpak run io.github.<kullanici>.DesktopHive
```

---

## Katkı

Katkılar memnuniyetle karşılanır. Başlamadan önce:

1. `CONTRIBUTING.md` dosyasını oku.
2. Bir sorun (issue) aç veya mevcut bir soruna "üzerimde" yaz.
3. Küçük, odaklı commit'lerle PR gönder.
4. Çeviri katkıları için `po/` dizinini kullan.

Hata bildirirken lütfen şunları ekle:

- Dağıtım ve sürüm (`cat /etc/os-release`)
- Masaüstü ortamı ve oturum türü (`echo $XDG_SESSION_TYPE`)
- `desktophive --version` çıktısı
- Sorunu yeniden üretme adımları

---

## Lisans

Bu proje [GPL-3.0](LICENSE) lisansı altında dağıtılır.

> FILL: Lisans dosyasını `LICENSE` olarak depoya ekle. Farklı bir lisans (MIT/Apache-2.0) düşünüyorsan README ve badge'leri güncelle.

---

## İngilizce Özet / English Summary

**DesktopHive** is a lightweight Linux desktop icon organizer: translucent, customizable cells, live Folder Portals, snapping alignment (12 px edges, 10 px between cells), Super+D protection, Quick Hide, file-manager context menus, image thumbnails with manual sorting, instant search, `.zip` backup/restore, and 12 languages including RTL support for Arabic and Urdu.

> FILL: Tam İngilizce README için `README.en.md` oluştur ve burada ona bağlantı ver.
