# Lexonomi Web (Alternatif Tasarım)

**Lexonomi** — 36 hukuk kaynağında 11 milyonu aşkın karar üzerinde anlam odaklı içtihat arama, kaynak gösteren hukuki araştırma ve belge geliştirme platformu için hazırlanan modern web arayüzü.

## Öne Çıkan Özellikler

- **Gece Göğünden Gün Işığına Tasarım Dili:** Yıldızlı gece göğü giriş alanı (`#070B24`), kobalt mavi vurgular (`#3048E8`), yumuşak buz/açık zemin (`#F6F8FF`) ve Inter + JetBrains Mono tipografi.
- **Canlı Ürün Vitrinleri:**
  - İnteraktif karar arama penceresi (İlgi / Güncel / Kelime sıralaması ve karar okuyucu)
  - Kayan özellik kartları şeridi ve yalnızca sistem arayüzünü gösteren canlı ürün akış videosu (`assets/hero-video-ui.mp4`)
  - 4 meslek grubuna özel sekmeli görünüm (**Avukatlar**, **Kurumlar ve Kamu**, **Mali Müşavirler**, **Bilirkişiler**)
  - İnteraktif hesaplama ve yönetim paneli (**AAÜT 2026–2027**, **Faiz**, **Adli Süre**, **Harç**, **Ajanda**, **Üyelik**)
- **Tutarlı Alt Sayfalar:** Tüm üst menü başlıkları ana sitenin görsel diliyle uyumlu ayrıntılı alt sayfalara açılır:
  - `moduller/` — Künye Arama, Kaynak Arama, Hukuki Araştırma ve Belge Geliştirme
  - `neden/` — Yerel sunucu mimarisi, 0 halüsinasyon ve araştırma omurgası
  - `panel/` — Hesaplayıcılar, ajanda ve kota yönetimi
  - `paketler/` — Aylık / yıllık geçişli Temel, Uzman ve Profesyonel paketler
  - `blog/` — Kategori filtreli hukuk & yapay zekâ yazıları
  - `sss/` — Sık sorulan sorular
  - `iletisim/` — Hızlı iletişim kanalları, konular ve ofis bilgileri

## Klasör Yapısı

```text
lexonomi-alternatif/
├── index.html          # Ana sayfa
├── style.css           # Ana sayfa ve alt sayfaların ortak stil dosyası
├── app.js              # Ana sayfa ve üst menü/video/panel etkileşimleri
├── subpage-app.js      # Alt sayfa sekme, filtre ve hesaplayıcı betikleri
├── assets/             # Görseller, sistem akış videosu ve simgeler
├── moduller/           # Modüller alt sayfası
├── neden/              # Neden Lexonomi alt sayfası
├── panel/              # Hesap Paneli alt sayfası
├── paketler/           # Paketler alt sayfası
├── blog/               # Blog listesi ve makaleler
├── sss/                # Sık Sorulan Sorular alt sayfası
└── iletisim/           # İletişim alt sayfası
```

## Yerel Olarak Çalıştırma

Herhangi bir derleme adımı gerektirmez; statik bir HTTP sunucusu ile doğrudan çalıştırabilirsiniz:

```bash
npx serve .
```

Ardından tarayıcıda `http://localhost:3000` adresini açabilirsiniz.
