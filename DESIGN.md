---
name: Apex DNS Changer
version: 1.0.0
theme:
  mode: dark-only
  palette:
    bg: '#0B0F19'
    surface: '#161D30'
    surface_active: '#232E4C'
    border: '#1E293B'
    border_active: '#8B5CF6'
    accent: '#6366F1'
    accent_hover: '#4F46E5'
    cyan: '#06B6D4'
    green: '#10B981'
    red: '#EF4444'
    amber: '#F59E0B'
    text_primary: '#F3F4F6'
    text_muted: '#9CA3AF'
typography:
  font_family: 'Segoe UI'
  mono_family: 'Consolas'
---

# 🎨 Apex DNS Changer Tasarım Sistemi (DESIGN.md)

Arayüzün değişmez görsel anayasası. Tüm renk, tipografi, boşluk ve bileşen
kararları buradan gelir; `ui/theme.py` bu dosyanın tek uygulama noktasıdır.
Yeni bir görsel değer eklenmeden önce buraya token olarak yazılır.

**Stil:** Koyu, sakin, tek ekranlı "network console" estetiği. Mavi-mor aksan,
düşük kontrastlı yüzeyler, renk yalnızca durum bilgisi taşıdığında kullanılır.

---

## 1. Makine Okunabilir Token'lar

```yaml
meta:
  name: Apex DNS Changer
  theme: dark-only
  base_window: { width: 560, height: 730 }
  card_content_width: 494   # 560 - 66
  font_family: "Segoe UI"
  mono_family: "Consolas"

colors:
  bg:            "#0B0F19"   # uygulama zemini
  surface:       "#161D30"   # kart / buton zemini
  surface_active: "#232E4C"  # seçili kart, hover zemini
  border:        "#1E293B"   # 1px kart çerçevesi, ayırıcı, badge zemini
  border_active: "#8B5CF6"   # seçili kart çerçevesi + radio dolgusu
  accent:        "#6366F1"   # birincil buton
  accent_hover:  "#4F46E5"
  cyan:          "#06B6D4"   # marka başlığı, hızlı gecikme, DoH butonu
  green:         "#10B981"   # < 30 ms gecikme, "Güvenli" badge
  red:           "#EF4444"   # timeout, DHCP sıfırlama butonu
  amber:         "#F59E0B"   # en hızlı yıldızı, DoH butonu, "Popüler" badge
  text_primary:  "#F3F4F6"
  text_muted:    "#9CA3AF"   # açıklama, ikincil etiket, pasif durum

semantic:
  latency_fast_ms: 30        # < 30  -> green
  latency_medium_ms: 60      # < 60  -> cyan, üstü -> text_muted
  timeout: red

typography:                  # (family, size, weight)
  title:       [Segoe UI, 16, bold]    # marka başlığı
  subtitle:    [Segoe UI, 9, normal]   # alt başlık, durum satırı
  card_title:  [Segoe UI, 10, bold]
  card_text:   [Segoe UI, 9, normal]
  badge:       [Segoe UI, 8, bold]
  latency:     [Segoe UI, 10, bold]
  star:        [Segoe UI, 12, bold]
  button:      [Segoe UI, 10, bold]
  mono:        [Consolas, 9, normal]   # DNS adresleri

spacing:                     # tkinter padx/pady birimleri (px)
  window_pad_x: 25
  window_pad_y: 15
  card_pad_x: 15
  card_pad_y: 10
  card_gap: 4                # kartlar arası dikey boşluk
  section_gap: 10
  footer_pad_y: 18
  footer_button_pad: 10

radii:
  note: "tkinter düz köşe kullanır; köşe yuvarlatma yok"
  card: 0
  button: 0

strokes:
  border: 1
  indicator: 12              # radio canvas boyutu, 2px çember
  divider: 1
```

---

## 2. Görsel Atmosfer

- Zemin `bg`, kartlar `surface`: aradaki fark yalnızca bir ton; gölge yok.
- Derinlik **çerçeve + yüzey tonu** ile kurulur, blur/gradient/glow yok.
- Aksan rengi ekranın %10'undan fazlasını kaplamaz: başlık, seçim çemberi,
  birincil buton.
- Renk anlam taşır: yeşil = hızlı, camgöbeği = orta/marka, kırmızı = hata,
  amber = vurgu. Dekoratif renk kullanılmaz.
- Metin hiyerarşisi üç kademe: `text_primary` başlık, `text_muted` açıklama,
  mono adres satırı.

---

## 3. Bileşen Reçeteleri

### DNS Kartı (`DnsCard`)
- `surface` zemin, 1px `border`, boşluk yok, `pady=4` ile istiflenir.
- Sol: 12px radio canvas (`border` çember; seçilide `border_active` dolu).
- Orta: `card_title` + opsiyonel badge → `card_text` açıklama → `mono` adres.
- Sağ: `latency` (varsayılan `-- ms`, `text_muted`), altında amber yıldız.
- Seçili durum: zemin `surface_active`, çerçeve `border_active`; badge zemini
  `border` kalır.
- Kartın tamamı tıklanabilir (`cursor="hand2"`), yalnızca radio değil.

### Badge
- Metin `"  {etiket}  "` (iki boşluk dolgu), `badge` fontu, zemin `border`.
- Renk sağlayıcıya ait: Oyun `cyan`, Popüler `amber`, Güvenli `green`,
  Reklamsız `red`, Aile `blue #3B82F6`, varsayılan `text_muted`.

### Üst Bilgi (Header)
- `bg` zemin, `window_pad_x` / `window_pad_y`.
- Marka `title` + `cyan`; alt satır `subtitle` + `text_muted`.
- Altında 1px `border` ayırıcı, tam genişlik.

### Bağlantı Çubuğu (`AdapterBar`)
- `bg` zemin; solda `card_title` etiket, ortada salt-okunur `TCombobox`
  (`surface` zemin, `border` çerçeve), sağda `subtitle` mevcut DNS özeti.
- Combobox listesi: zemin `surface`, seçim `surface_active`.

### Özel DNS Formu (`CustomDnsForm`)
- `surface` kart; iki `Entry` yan yana, genişlik 16, aralarında 5px.
- Geçersiz giriş: ipucu satırı `red`, `card_text`.

### Alt Bilgi (`StatusFooter`)
- `bg` zemin, `footer_pad_y`; üstte tek satır durum metni (`subtitle`).
- Altında eşit genişlikte buton satırı: Test (cyan), DoH (amber), DHCP (red),
  Detaylar (`text_muted`), DNS Uygula (`accent` zemin + `text_primary`).
- Buton: düz, `bd=0`, `padx/pady=10`, `button` fontu; hover zemini
  `surface_active`, birincil butonda `accent_hover`.
- Devre dışı: tkinter varsayılanı; metin rengi korunur.

### Detaylar Penceresi (`details.py`)
- Ayrı `Toplevel`, `bg` zemin, `window_pad_x=18`.
- Başlık `title` + `cyan`, alt başlık `subtitle`; içerik tablo satırları
  `card_text`, etiketler `mono`, satır arası 1px.

---

## 4. Kesin Kurallar

### ✅ Yapılması gerekenler
1. Her yeni renk/font önce `ui/theme.py` sabiti, sonra bu dosyada token olur.
2. Widget'lar rengi `theme.COLOR_*` üzerinden okur; hex değeri widget içine
   gömülmez.
3. Durum değişimi (seçim, gecikme, hata) rengi ve metni birlikte değiştirir;
   renk tek başına anlam taşımaz.
4. Türkçe ve İngilizce metin aynı bileşende aynı hiyerarşiyi korur; çeviri
   anahtarları `i18n/catalog.py` içinde kalır.
5. Kontrast: `text_muted` yalnızca ≥9pt metinde; kritik uyarılar
   `text_primary` veya `red` kullanır.
6. Yeni bileşen eklerken mevcut boşluk ölçeğinden (25/18/15/10/4) şaşmadan
   seçim yap.

### 🚫 Yasaklar
1. Açık tema, tema anahtarı veya kullanıcıya renk seçimi sunmak — arayüz
   yalnızca koyu temadır.
2. Gradient, gölge, blur, glow, yuvarlatılmış köşe, animasyonlu geçiş.
3. Dekoratif renk: her rengin bir durum karşılığı olmalı.
4. Yeni font ailesi (Segoe UI / Consolas dışında) veya 16pt üstü başlık.
5. Sabit hex değerini `ui/` içine doğrudan yazmak (istisna: sağlayıcı
   `badge_color`, `core/providers.py`).
6. 560px genişlikte alt bilgiye beşten fazla buton veya kısaltılmamış uzun
   etiket eklemek: 5 eşit sütunda etiket taşması `screenshots/main.png`'de
   görülür (DETAYLAR / DNS UYGULA kırpılır). Buton eklenirse etiket kısaltılır
   veya satır ikiye bölünür.
7. Kart yüksekliğini sabitlemek; içerik (`latency` iki satır olabilir) kartı
   büyütür.
8. `screenshots/` dışındaki medyayı `ui/` veya paket çıktısına gömmek.

---

## 5. Doğrulama

Arayüz değişikliğinden sonra:

```bash
python main.py --no-elevation
python -m unittest discover -s tests -t .
python -m ruff check .
```
