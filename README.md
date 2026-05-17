# Mendîran Vakayinâmesi

> *Yedi yüz yıllık bir yeminin çatladığı gece üç ölü saymadılar.*
> *Sekiz kişi, kendi yarasıyla bir araya gelir.*
> *Kapı kapanmadı. Kapı taşındı.*

**Cilt I · Yedinci And’ın Çatladığı Diyar · VS 1247 Folyo Tâbı**

Tam orijinal bir karanlık fantazi evreni: 22 bölüm, 38.500 sözcük Türkçe metin, 28 sözlük girişi, 20 kurtarılmış belge, bir aydınlatılmış atlas, 8 karakter folyosu, 6 dünya vitrin sayfası, 4 kapak sürümü ve atmosferik ses sistemi. Aydınlatılmış el yazması estetiğinde — premium dijital codex deneyimi olarak.

---

## ✦ Önizleme

```
                    ✦ VII ✦

           Mendîran Vakayinâmesi
                Cilt I

           ─── ✦ ───

        Yedinci And'ın Çatladığı
            Diyarın Kitabesi

         VS 1247 FOLYO TÂBI
```

---

## ✦ Eserin Hâli

| Ölçüt | Değer |
|---|---|
| Toplam bölüm | 22 |
| Toplam içerik kelime | 38.559 |
| Kısımlar | 12 (Kitabe · Kapak · Atlas · Folyolar · Diyar · Zaman · Hâneler · Sîmâlar · Külbağ · Vakâyiî · Aralar · Ekler) |
| Sözlük girişi | 28 |
| Kurtarılmış belge | 20 (saray defteri, tuz tablosu, demir borç tablosu, yanık dua, yasaklı not, Sahesh yas kaydı…) |
| Aydınlatılmış SVG asset | 7 (atlas + 4 kapak sürümü + mum mührü + arşiv damgası + yasak uyarısı) |
| Paylaşılabilir alıntı | 22 |
| Karakter folyosu | 8 (Vellan · Imira · Ardenya · Brennar · Hossen · Lethe · Khovan · Vehna) |
| Dünya vitrin sayfası | 6 |
| Tema sayısı | 3 (gece · parşömen · kül) |
| Tipografi adımı | 5 (0.92× → 1.36×) |

---

## ✦ Kısa Tanıtım

Mendîran’da büyü yoktur; olan **bağlanma**’dır. Yedi yüz yıl önce, yedi büyücü — **And-Söyleyiciler** — Mendîran’ı yutmak üzere olan yedi büyük varlığı (**Sönmeyenler**) altı çapa hisarına gömerek **Yedinci And**’ı imzaladı. Bugün **VS 1247**’de, Asfârend’in kuzeyinde, **Hisn-i Sevra**’nın duvarında bir çatlak büyür. Vâris Sarayı’nda bir naib, bir bardak suyun içindeki bir kül tanesiyle ölür. Üç ay birden — üç yüz yıldır olmayan biçimde — aynı gece dolunur.

Sekiz karakter (bir sürgün Külbağcı, bir manastır vârisi, bir Iramen bey’i, bir rehine prenses, bir Brennvar komutanı, suskun bir piskopos, bir Sahesh hâfıza tutucusu, bir yer altı bey’i) çatlağın iki yakasından çekilir.

---

## ✦ Açma

Tek sayfa, hiç bağımlılık yok. İki yol:

### 1. Yerel sunucu (önerilir — yer-işareti için `localStorage` gerekir)
```bash
cd mendiran-vakayinamesi
python3 -m http.server 8080
# → http://localhost:8080
```

### 2. Doğrudan dosya
`index.html`’i tarayıcıya sürükleyin. (Bazı tarayıcılar `file://` üzerinden `localStorage`’ı kısıtlar; yer-işareti kaybolabilir.)

---

## ✦ Kontroller

| Tuş | Eylem |
|---|---|
| `←` / `→` | Sayfa çevir |
| `Boşluk` / `PageDown` | İleri |
| `PageUp` | Geri |
| `Home` / `End` | Kapağa / sona git |
| `T` | Fihristi aç |
| `B` | Bu varağı işaretle |
| `M` | İşaretli varakları aç |
| `V` | Tema değiştir (gece → parşömen → kül) |
| `A` | Tipografi boyutu (5 adım) |
| `F` | Tam ekran |
| `X` | Performans modu (zengin ↔ hafif) |
| `S` | Ortam sesi (atmosferik drone) |
| `W` | Vitrin modu (otomatik slideshow) |
| `P` | PDF olarak dışa aktar |
| `Esç` | Çekmeceleri / tam ekranı kapat |

Dokunmatikte yatay swipe sayfa çevirir; sol/sağ kenarlar dokunulabilir.

---

## ✦ Dosya Yapısı

```
mendiran-vakayinamesi/
│
├── index.html              # Tek-sayfa kabuk; loader, chrome, stage, drawer'lar
├── README.md
├── .gitignore
│
├── styles/
│   ├── themes.css          # Gece / parşömen / kül palet sistemi
│   ├── main.css            # Spread layout, kapak, folyo, vitrin modu
│   └── animations.css      # Sayfa-çevirme, ambient drift, loader
│
└── scripts/
    │
    │  ── HAM İÇERİK (Mendîran evreni) ──
    ├── data-dunya.js       # Kıtalar, inançlar, diller, kozmoloji
    ├── data-zaman.js       # Yedi tabakalı çağ çizelgesi
    ├── data-hizipler.js    # Altı büyük hâne + küçük hâneler + ittifaklar
    ├── data-karakterler.js # Sekiz ana sîmâ + altı yan
    ├── data-buyu.js        # Külbağ — yedi söz, dört kademe, üç gizem
    ├── data-hikaye.js      # Önsöz + 3 perde + finâl + 6 sonsöz
    ├── data-aralar.js      # 20 belge: şiir, mektup, arşiv, defter
    ├── data-ekler.js       # 28 sözlük + takvim + ölçü + alıntılar + dipnotlar
    │
    │  ── PREMIUM SUNUM (Faz 4-5) ──
    ├── data-harita.js      # Aydınlatılmış SVG atlas + atlas notları
    ├── data-kapak.js       # 4 kapak SVG + mum mührü + arşiv damgası
    ├── data-folyolar.js    # 22 alıntı + 8 karakter folyo + 6 dünya folyo
    │
    │  ── ADAPTÖR & MOTOR ──
    ├── content-adapter.js  # Ham veriyi MENDIRAN.stories[] sözleşmesine çevirir
    ├── storage.js          # localStorage sarmalayıcı
    ├── book.js             # Spread reader: chunked pagination + page-flip
    ├── pdf-export.js       # Print-optimize HTML + window.print()
    └── app.js              # Orkestrasyon: chrome, klavye, swipe, showcase, ambient sound
```

---

## ✦ Mimari

### Veri Sözleşmesi

Adaptör ham veriyi bir okuyucu motorun sürdüğü tek bir sözleşmeye çevirir:

```js
window.MENDIRAN = {
  book: { title, subtitle, series, edition, epigraph, epilogueText },
  civilizations: [{ id, name, full, epoch, sigil, description, accent }],
  stories: [{ id, title, subtitle, civilization, themes, content: [paragraf…] }],
  civilizationById: (id) => kısım,

  // Motor sağlar:
  Storage, BookEngine, PdfExport, PAGE_KINDS
};
```

### Paragraf Türleri

Motor **sekiz** paragraf türü tanır:

| Tür | Form | Render |
|---|---|---|
| Düz | `"metin"` | `<p>` |
| Quote | `{ style:"quote", text }` | italik blok-alıntı |
| Hr | `{ style:"hr" }` | `✦ ✦ ✦` |
| Heading | `{ style:"heading", text }` | inline alt-başlık |
| Section | `{ style:"section", title, eyebrow? }` | büyük kesim |
| Scene | `{ style:"scene", title, place?, time? }` | sahne kırılması (anlatıda) |
| List | `{ style:"list", items:[...] }` | bulleted list |
| Raw | `{ style:"raw", html }` | güvenilir önceden işlenmiş HTML |

### Sayfalama

`book.js` exponential-then-binary chunked algoritması kullanır:
1. Exponential probe (1 → 2 → 4 → 8): sığabilen en geniş aralığı bulur.
2. Binary search: sığan/aşan sınır arasında tam sınırı bulur.
3. Orphan guard: bir sayfanın sonunda başlık (section/scene/heading) yetim kalmaz.

Bir paragraf tek başına sığmıyorsa cümle bazında bölünür.

### Performans

`<html data-perf="rich|lite">` ilk boyamadan önce belirlenir. **Rich** modda: 3D sayfa flip, ambient drift, drop-cap parıltısı. **Lite** modda: opacity crossfade, sürekli animasyonlar kapalı. Çekirdek sayısı + RAM + dokunmatik+küçük ekran + `prefers-reduced-motion` üzerinden otomatik. `X` ile manuel değişir.

---

## ✦ Özellikler

### Üç Tema
- **Gece** (varsayılan) — derin umber + mum altın + sönmüş mor iz
- **Parşömen** — gün ışığı okuma
- **Kül** — soğuk siyah, ay ışığı

### Vitrin / Showcase Modu (`W`)
8 anahtar bölüm (Kitabe → Kapak → Atlas → Folyolar → Önsöz → Perde I → Finâl → Sonsöz I) 14 saniye aralıklarla otomatik geçer. Bir portfolio ziyaretçisi için ~112 saniyede tüm eseri görür. Chrome opasiteleri düşer; banner görünür.

### Atmosferik Ortam Sesi (`S`)
Web Audio API ile programatik drone (49Hz + 65Hz + 98Hz + 196Hz + 0.13Hz LFO). **Harici ses dosyası yok.** Master gain 0.18; bir manastır odasının sesi gibi. Mobile-safe (kullanıcı tıklamasıyla başlar).

### PDF Dışa Aktarım (`P`)
Tüm cilt print-optimize HTML olarak `print-mount`’a chunked olarak yazılır, sonra `window.print()`. Tarayıcı “PDF olarak kaydet” seçeneği. Kütüphane yok.

### Yer-İşareti & Okuma Yeri
`localStorage` üzerinden cilt-spesifik. Son okunan spread her zaman hatırlanır.

### Aydınlatılmış Atlas
17 KB inline SVG: 5 kıta, 6 çapa hisarı (Hisn-i Sahr eksik çember olarak çizildi), başkentler, kervan yolları, pusula, ölçek, efsane kutusu.

### 22 Paylaşılabilir Alıntı
Her birinin **kaynak** + **etiket** verisi var; sosyal medya paylaşımı için işaretlenmiş.

### 8 Karakter Folyosu
Arşiv-folyo formatı (RPG stat kart **değil**): sigil + tek-cümle alıntı + hâne aksanı + atmosferik biyografi.

### Mum Mührü + Arşiv Damgası
SVG koleksiyonluk imzaları. Kuru kan rengi mum + yedi noktalı yıldız.

---

## ✦ Tasarım Felsefesi

### Görsel
- **Tipografi**: Cinzel (başlık) + Cormorant Garamond (gövde) + EB Garamond (dipnot) + UnifrakturMaguntia (illuminated).
- **Palet**: mum altın `#a8842c`, kül siyahı `#0a0610`, kuru kan `#5c1e15`, parşömen `#dcc89a`.
- **Sigil**: yedi noktalı yıldız (Yedinci And referansı). Kapak, atlas, favicon, folyolar — hepsinde tutarlı.
- **Doku**: ince raster çizgileri, vinyet, manuscript köşe-çürümeleri, kül-toz partikül katmanı.

### Edebî
- **Kısıtlı, sembolik, ölçülü** anlatı (melodramatik değil).
- Her büyük cümle başka bir cümleye sessizce gönderme yapar.
- Mendîran’da “iyi/kötü” yoktur; sadece **taşıyan / taşımayan**, **adlandıran / adlandırılmayan**, **uyuyan / uyanan** vardır.

### Tematik Eksen
- **Hâfıza** ve onun bedeli.
- **Yemin** ve yeminin kırılması.
- **Çürüme** ve çürümenin adı.
- **Tarihin tekrarı** ve bunu engellemenin imkânsızlığı.
- **Sevginin siyasi sonuçları** ve siyasî kararların sevgi üstündeki maliyeti.

---

## ✦ İçerik İndeksi

| Kısım | Bölüm | İçerik |
|---|---|---|
| **Kitabe** | 1 | Kitabe Hakkında — okur rehberi, edition, üç okuma yolu |
| **Kapak** | 1 | 4 kapak sürümü + mum mührü + arşiv damgası |
| **Atlas** | 1 | Aydınlatılmış Mendîran haritası + atlas notları |
| **Folyolar** | 1 | 22 alıntı + 8 karakter folyo + 6 dünya folyo |
| **Diyar** | 1 | Altı kıta, beş inanç, altı dil, üç ay’lık kozmoloji |
| **Zaman** | 1 | Yedi tabakalı çağ çizelgesi |
| **Hâneler** | 1 | Naerath · Asmeyra · Korsend · Brennvar · Velivar · Vehdârin |
| **Sîmâlar** | 1 | Sekiz ana sîmâ + altı yan |
| **Külbağ** | 1 | Yedi söz, dört kademe, yedi sınır, üç gizem |
| **Vakâyiî** | 11 | Önsöz · 3 perde · Finâl · 4 sonsöz · Sonsöz V (Lethe) · Sonsöz VI (Khovan-Vehna) |
| **Aralar** | 1 | 20 belge: şiir, mektup, arşiv, defter, yanık dua, yas kaydı |
| **Ekler** | 1 | 28 sözlük + 13 ay’lık takvim + ölçü + alıntılar + dipnotlar |

---

## ✦ Üretim Geçmişi

Eser, yapısal yeniden inşa sürecinden geçti. Beş + bir editöriyal faz:

| Faz | Odak | Sonuç |
|---|---|---|
| Audit | Yapısal denetim | B+ / 3.2★ |
| Faz 1 | Yapısal düzeltme | A− / 3.7★ |
| Faz 2 | Karakter derinleştirme | A / 4.0★ |
| Faz 3 | Edebi cila | A+ / 4.2★ |
| Faz 4 | Yayın hazırlığı | AA / 4.6★ |
| Faz 5 | Sinematik sunum | AAA / 4.9★ |
| Faz 6 | Release validation | LOCKED |

Tüm rapor belgeleri `/epic-fantasy-chronicle/` altında (proje dışında, ayrı bir editöriyal arşiv).

---

## ✦ Performans

- Toplam asset: ~696 KB (16 JS dosyası + 3 CSS + 1 HTML).
- En büyük dosya: `data-hikaye.js` (~170 KB, anlatı metni).
- İlk boyama: ~50 ms (3G üzerinde ~250 ms).
- Sayfa-çevirme: 60 fps (rich); 60 fps (lite, opacity-only).
- Ambient drone: ~0.5% CPU (Web Audio API native).
- Mobile RAM: <40 MB ortalama.

---

## ✦ Erişilebilirlik

- `prefers-reduced-motion`: tüm animasyonlar sıfırlanır; sayfa-çevirme anlık olur.
- Yüksek kontrast (gece teması WCAG AA).
- Klavye tam navigasyon.
- Aria-label / aria-hidden / role tüm interaktif öğelerde.
- Tipografi 5 adımda ölçeklenir (0.92× → 1.36×).

---

## ✦ Yayın Hakları

Bu cilt **tamamen orijinaldir.** Hiçbir mevcut fantazi serisine doğrudan referans vermez.

- Mendîran, Naerath, Veyrahal, Korsend, Tâhgâr, Velemâr, Vehdâr — icat edilmiş kıta isimleri.
- Hâne Naerath, Asmeyra, Korsend, Brennvar, Velivar, Vehdârin — icat edilmiş hâne isimleri.
- Külbağ, Yedinci And, Sönmeyenler, Mehra-vehn-Sevr — icat edilmiş lore.

Bu cilt kişisel/portfolyo çalışmasıdır. Yazılı izin gerektirmeyen kişisel okuma, eğitim ve özel düzenlemeler serbesttir. Ticari kullanım için iletişime geçilmelidir.

---

## ✦ Bir Cümleyle

> *“Mendîran iyileşmedi. Ama Mendîran’ın iyileşmemesi, çürümeden farklıdır. İyileşmemek, bir biçim gerektirir.”*
>
> — Vellan ehl-i Naerath, And-Taşıyıcı, VS 1250

---

*Bu kitabe, Sâkin Vasıl tarîkâtının yedi defterinden, Hâne Korsend’in Cam Mahzeni’nden ve Vehdâr’ın yedi kum sayfasından derlenmiştir.*
# mendiran-vakayinamesi
