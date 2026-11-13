# CutMaker Robotic — Unslop Raporu

> **GÜNCELLEME:** Bu rapor uygulanmıştır (2026-11-13). `index.html`, `style.css`, `script.js`
> tüm geçişlere göre yeniden yazıldı. Final logo (kullanıcı seçimi): **"plakada C"** —
> sarı sac plakası, içinden kesilen C ve kesimi devam ettiren robot noktası
> (`images/logo-mark.svg`, `images/favicon.svg`, `images/favicon.png`).
> Eski `logo.png` artık kullanılmıyor (dosya duruyor; isterseniz silin).
> Diğer logo alternatifleri `images/logo-secenek/` klasöründe duruyor.

Tarama: index.html + style.css + tarayıcıda tam sayfa görüntü.
Kodda değişiklik **yapılmadı**; bu dosya uygulama talimatıdır.
unslop by @heydamir (CC BY 4.0) yöntemiyle hazırlanmıştır.

---

## Yön

- **Ürün:** Sacın üzerine manyetik olarak kilitlenen, bagajda taşınabilen (<20 kg) mobil otonom plazma kesim robotu; KOBİ imalatçılar, tersaneler ve şantiyeler için.
- **Karakter:** sağlam, keskin, atölye sıcaklığı
- **Dünya:** koyu çelik sac, atölye zemini, ağır iş makinesi sarısı — nötrler sıcak metalik grafit, aksan tek renk sarı
- **Anlar:** (1) Hero'daki gerçek CAD render sessiz zeminde, (2) galeride gerçek saha fotoğrafları büyük ve temiz. Yeni görsel üretmeye gerek yok; ürünün kendi görselleri güçlü.
- **İmza:** plazma kesim yolu motifi — bölüm başlıklarının altında ince kesikli "kerf çizgisi". Aksan sarı yalnızca birincil aksiyonda ve en önemli tek sayıda.

---

## Palet (style.css :root üzerinde değişecek)

```css
:root {
  /* sıcak metalik grafit rampası */
  --bg: #141311;            /* sayfa zemini */
  --surface: #1D1B18;       /* kart zemini */
  --surface-2: #262320;     /* hover / basamak */
  --border: rgba(244, 242, 238, 0.08);   /* saç teli — tek çizgi kalınlığı */
  --border-hover: rgba(244, 242, 238, 0.16);

  /* üç metin rolü — başka ton yok */
  --text-1: #F4F2EE;
  --text-2: #B3AEA5;
  --text-3: #7E7970;

  /* aksan — ağır iş makinesi sarısı */
  --accent: #FFC400;
  --accent-hover: #FFD54A;
  --on-accent: #141311;     /* sarı zeminin üstündeki metin/mükemmel kontrast */
}
```

- **Cyan tamamen çıkar.** İki aksanlık dağınıklık tek sarıya iner.
- **Turuncu #FF6B00 çıkar** — yerini logoyla da uyumlu olmayan ama ürünün kendisinin rengi olan sarıya bırakır.
- Glowsuz: tüm `box-shadow` turuncu/cyan gölgeler silinir. Koyu temada derinlik yüzey basamağı + saç teli çerçeveyle verilir.
- Glass (`backdrop-filter`) silinir; kartlar düz `--surface` + hairline çerçeve.
- Radyal yıkamalar silinir: hero arka planı, market "highlight" kartı, contact-box.

---

## 1. Boşluk

- Bölüm dikey ritmi: `100px` → `96px` (4'ün katı), mobil `64px`.
- Kart padding: `32px` → `24px` (problem/spec kartları), kartlar arası gap `24px` kalır.
- Hero padding `150px/90px` → `152px/96px` (nav 64 + nefes payı, 4'ün katı).
- Nav yüksekliği ~64px; logo 42px → 36px, linkler 15px 500.
- Sayfa kenarı `24px` → `32px` (masaüstü).
- `border-radius: 99px` pill rozet → 8px; her şey pil değil.

## 2. Renk

- `.gradient-text` silinir → başlığın ikinci satırı **düz sarı** `--accent` (4.5:1'in altında kalmaması için sarı zeminde değil, koyu zeminde sarı metin kullanılıyor; kontrast ~10:1).
- `.glow-orb` + `.orb-1/.orb-2` tamamen silinir.
- `.hero-section` radyal turuncu yıkama → düz `--bg`.
- `.badge` (hero üstü rozet) turuncu pill + nabız atan nokta → sade metin: `color: var(--text-2)`, nokta yok veya 6px statik sarı nokta.
- `.nav-btn`, `.btn-primary` → `background: var(--accent); color: var(--on-accent);` glow'suz; hover yalnız `--accent-hover`.
- `.market-card.highlight` radyal turuncu + glow → normal yüzey + 2px sarı üst çizgisi (veya sarı hairline çerçeve). Tek vurgu SAM kartında kalsın, o doğru tercih.
- `.contact-box` radyal yıkama → `--surface`.
- Hover çerçeveleri: tüm kartlarda turuncu border-hover → `--border-hover`. Sarı çerçeve **yalnız** bir karta (SAM) verilir.
- `.spec-number`, `.card-metric` beyaz kalır; sarı sayı yalnız hero istatistiklerinden birinde (2.500 $) ve market SAM değerinde.

## 3. İkonlar

- Tüm emojiler lucide line ikonlarına geçer, **18px, 1.5 stroke, tek renk `--text-2`**:
  - hero floating ⚡ → `zap`, 🤖 → `scan-arm`/`bot` — ama aşağıdaki yerleşim notuna göre bu kartlar zaten kaldırılıyor
  - özellikler: 🎯 `file-code-2`, 📸 `camera`, ⚡ `zap`, 📱 `wifi`
  - problem: ⏱️ `clock-4`, 👨‍🏭 `user-x`, 📉 `trash-2` (fiyat/kayıp anlamına göre)
  - iletişim: 📍 `map-pin`, ✉️ `mail`, 📞 `phone`, 💬 `message-circle`, 🌐 `globe`
- İkon kutusu her satırda aynı genişlikte (28px), ikon–metin gap'i sabit 12px.
- Emoji kutularının arka plan dolgusu (kırmızı/amber/turuncu tint) silinir — ikon metin renginde, kutusuz veya tek hairline kutu.

## 4. Metin

- "Harici bilgisayara gerek yok!" → "Harici bilgisayara gerek yok"
- Hero açıklama: "...otonom plazma kesim devrimi." → "...otonom plazma kesim robotu."
- "sıfır hata ile kesim yapar" → "her kesimde tekrarlanabilir sonuç"
- "piyasadaki her torç başlığı ile kusursuz entegrasyon" → "piyasadaki standart torç başlıklarıyla uyumlu"
- "mikron seviyesinde kesim" → "±0,2 mm hassasiyetle kesim" (sayfa zaten bu rakamı veriyor; mikron plazma kesim için abartı)
- Rozet metni kalır (belgelendiğinizi doğruladınız), sadeleşir: "Türkiye'nin ilk mobil otonom plazma kesim robotu" — nokta yok, pill yok.
- Bölüm alt başlıkları BÜYÜK HARF + letter-spacing'ten çıkar → `font-size: 13px; font-weight: 500; color: var(--text-3)` sentence case. Ya da tamamen silinip başlık yalnız bırakılır.
- Footer "Designed for Next-Generation Industrial Automation" → silinir ya da Türkçe tek satır gerçek bilgi.
- Sayı biçimi tekleşir: para birimi sonda ve Türkçe binlik ayraç: `2.500 $`, `25.000 $`, `700 M$ – 1,9 Mr$`; yüzdeler `%43,2` biçiminde; tümü `font-variant-numeric: tabular-nums`.

## 5. Tipografi

- Ağırlık tavanı 600: logo 800 → 600, tüm 700 başlıklar → 500/600. Hiyerarşi boyut + renkle.
- Font çifti kalabilir: Space Grotesk (başlık — teknik karaktere uyuyor) + gövde. Gövde için daha "endüstriyel" bir seçenek istenirse: **IBM Plex Sans** (400/500) — makine dünyasının tipli, dik harfleri. İkisi de tek satırla değişir.
- letter-spacing: 46px başlıkta `-1px` kalabilir; 12–15px metinlerde negatif tracking sıfırlanır.
- Küçük metin renk basamakları: 14px metin `--text-2`, 12px etiket `--text-3`.

## 6. Yerleşim

- Hero split yapısı **korunur** — zaten doğru tercih.
- Yüzen rozetler (badge-top/badge-bottom) silinir; "±0,2 mm THC" ve "SCARA Kinematik" bilgileri hero istatistik şeridine katılır veya görselin altına tek satır sessiz açıklama olur.
- Hero istatistikleri: dört eşit sütun iyi; tek değişiklik — değerlerden yalnız biri (2.500 $) sarı, üçü `--text-1`.
- Görsel kartı: `visual-card` radyal zemin + turuncu drop-shadow yerine `--surface` + hairline; robot görselindeki `drop-shadow` ve `float` animasyonu silinir. Render'ın kendisi sayfanın "an"dır, sessiz zeminde dursun.
- Galeri dikey fotoğraflar (1536×2048) `object-fit: cover` ile ortadan kırılıyor → `object-position: center top` ve 280px → 320px yükseklik, ya da 2+2 yerine 1 büyük + 3 küçük ritmi.
- İletişim: tek sütun bilgi kartları 2 sütundan 1 satır × 5 satıra düşürülebilir (solda ikon sütunu hizalı) — mevcut 2 sütun da kabul edilebilir, ama kart içi gap 16px → 12px.

## 7. Detaylar

- **İmza detay — kerf çizgisi:** bölüm başlıklarının altında 48px genişliğinde kesikli sarı çizgi: `border-top: 2px dashed var(--accent); width: 48px;` sadece burada, başka hiçbir yerde değil.
- Nested radius: dış kart 16px ise iç eleman 12px; 18px/12px/8px mevcut ölçeği tutulur ama pill'ler (99px) kaldırılır.
- Rozetler (gallery-tag, market-badge): renkli pill değil → mono/sessiz metin: `font-size: 12px; color: var(--text-3);` "Atölye Testi", "Ağır Sanayi" düz metin.
- Favicon ve `logo.png` 1,7 MB — sayfayı yavaşlatıyor; 64×64 favicon ayrı dosya olarak kesilmeli.

## 8. Görseller

- Hiç görsel üretilmeyecek — hero CAD render + kinematik şeması + gerçek saha fotoğrafları ürünün gerçek "anı"ları. Bu zenginliği koruyup etrafını sessizleştirmek run'in kendisi.
- **Logo düz çizim (istediğiniz gibi):** mevcut parlak amblem yerine —
  - İşaret: sarı düz renkte SCARA kol silueti (logodaki kolun sadeleştirilmiş geometrisi), sağ altta ince kesikli kesim yolu,
  - Kelime: "CUTMAKER" Space Grotesk 600, altında küçük "ROBOTIC" letter-spaced değil, normal,
  - Circuit-board izleri, metalik gradyan, parıltı, köşedeki parıltı ✨ glifi: hepsi çıkar.
  - Tek dosya: SVG (flat, tek renk + sarı) — hem logo hem favicon buradan üretilir.

## 9. Hareket

- `--transition: all ...` → `transition: background-color 150ms ease-out, border-color 150ms ease-out, color 150ms ease-out;` tek eğri.
- Kart hover translateY(-4/-6px) + görsel scale(1.05) → silinir; hover yalnız çerçeve + yüzey basamağı.
- `float` (4s sonsuz) ve `pulse` (nabız noktası) silinir.
- Basma: `transform: scale(0.98)` yalnız butonlarda.
- Sayfa girişinde tek animasyon: hero içeriğine 300ms fade + 8px yükselme, elemanlar 40ms aralıklı. Başka giriş animasyonu yok.

---

## Yapılacaklar sırası (kod yazılırken)

1. style.css `:root` paleti değişimi
2. Glow/orb/gradient/glass temizliği
3. Emoji → lucide ikon değişimi (index.html)
4. Metin düzeltmeleri (index.html)
5. Tipografi + uppercase etiket düzeltmeleri
6. Hero yerleşim + yüzen rozetlerin sökülmesi
7. Kerf çizgisi imza detayı + radius/rozet detayları
8. Logo düz çizim (yeni SVG) + favicon
9. Hareket kuralları
