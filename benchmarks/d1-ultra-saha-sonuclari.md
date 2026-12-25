# Gerçek Saha Kıyaslaması: Liquid AI `d1.2-ultra`

`scripts/verify_d1.py` + `scripts/crop_and_verify.py` hattının **29 gerçek Osmanlı defterindeki (`BOA, NFS.d` + `ML.VRD.TMT.d`, 1831–1861)** üretim metrikleri ve olumsuz bulguları. *(Kamuya açık tarihsel kayıtlar; yaşayan verisi veya ham tarama görseli içermez.)*

## 1. Özet Metrikler

| Ölçüt | Değer |
| :--- | :---: |
| Taranan defter | **29** (`BOA, NFS.d` + `ML.VRD.TMT.d`, 1831–1861) |
| Benzersiz kırpıntı | **826** (`384.357` token → `$0.01614`) |
| Çapraz defter çifti | **370** (`282.278` token → `$0.01186`) |
| Toplam çağrı / token | **1.196** · **`666.635` girdi** (`output_tokens = 0`) |
| Maliyet (`$0.042 / 1M`) | **`$0.028`** |
| Hane-sınırı mutabakatı (`NFS.d 582` + `663`) | **`311/314` (`%99,0`)** — 3/3 gerçek yapısal bulgu |
| Ömerli `1831 ↔ 1842` (25 çift) | **`11/11` `ayni_kisi`**, **`14/14` `farkli_aile`** (0 FP, 0 FN) |

## 2. A/B Kalibrasyon Testi (`4` kırpıntı, `1.005` token, `$0.00004`)

| Kırpıntı (`BOA, NFS.d 582`, 1831) | Gerçek | `noul` (Doğru vs Yanlış) | `choice` | Sonuç |
| :--- | :--- | :--- | :--- | :--- |
| `nfs582-omerli-s1.jpg` | `ابراهیم بن محمد` (yaş `٧٦`) | Ad: **`0.83`** vs **`0.03`** | `76` (`0.43`) | Keskin ad ayrımı (`Δ = +0.80`, *yes-bias* yok) |
| `nfs582-karakadilar-s19__yas.jpg` | `٥٥` (eski hata `35`) | `55`: `0.21` · `35`: `0.16` | `belirsiz` (`0.51`) | Kırmızı çizgili/şerhli rakamda kararsız |
| `nfs582-omerli-s5__yas.jpg` | `٤٠` (eski hata `60`) | `40`: `0.20` · `60`: `0.31` | `30` (`0.51`) | **`٤` → `٣` hatası** |
| `nfs582-karakadilar-s28__yas.jpg` | `٤` (4) | Belirsiz: `0.31` | `3` (`0.68`) | **`٤` → `٣` hatası** |

**Tam-Sayfa Başlık Testi (Olumsuz):** `NFS.d 663` 42 çift-sayfa (`960 px`, `$0.00442`) → başlıklar `~20 px`, skorlar `0.05–0.34`.

**Mimari Karar:**
- **Kullan:** Dar kırpıntı (`ad_ve_metin_uyumlu`, `hane_basi_mi`, `serh_var_mi`, `okunabilirlik`) ve hane-bağlamlı JSON eşleştirme.
- **Kullanma:** El yazısı Doğu Arapça yaş rakamları (`٢/٣/٤/٥/٦`) ve `960 px` çift-sayfa başlık taraması → büyük VLM + `crop --zoom 2.5 --nearest` + insan gözü.

## 3. Görsel Kırpıntıda Yakalanan Gerçek Hatalar

### A. Paleografik Düzeltmeler (`🔴 Öncelikli`)
1. `ML.VRD.TMT.d 4867`, Hâne 20 (1846): `قائم والده سی شایسته بنت عثمان` (*Şayeste*) → **`قائم والده سی عائشه بنت عثمان` (*Âişe bint Osman*)**; üst kenar genişletildi.
2. `NFS.d 615` s. 19 & `NFS.d 616` s. 10 (1840–1843): `tâbi-i Koçoğlu` → **`قوج اوغلی دیوانی تابع قوجه علی` (`tâbi-i Kocaali[?/Kocaeli?]`)**.

### B. Kesik / Kaymış Kutular
`NFS.d 582`, `663`, `4867`, `9303`, `9305`'te **8 kesik kutu** (`hatibler-s7__serh`, `ishakcilar-s26__serh`, `muratlar_himmetli-s2__serh`, `muratlar_himmetli-s9__baba`, `muratlar_himmetli-s6__lakap`, `tmt4867-cavuslu-h20__serh_kaimvalide`, `nfs9303-ishakcilar-s1`, `nfs9305-kasikci-s1`) `0.27–0.49` ile yakalandı; genişletince `0.46 → 0.76` ve `0.46 → 0.63` sıçradı.

### C. Hane-Sınırı Denetimi (`NFS.d 582`: 177 + `663`: 137 = `314` kayıt, `$0.00724`)
- Gerçek reisler `hane_basi_mi = 0.85–0.99`; `oğlu/karındaşı/torunu` `0.04–0.27`.
- **311/314** mutabakat; 3/3 ayrışma gerçek:
  - `nfs582-ishakcilar-s12` (`Mezbûr Mehmed'in oğlu Nu'mân`, yaş 2, `0.08`): parser `"Mezbûr Mehmed'in oğlu"`nu `akrabalik` yerine `lakap`'a attığı için çocuk hane reisi görünüyordu.
  - Diğer 2'si (`güveyi` ve ayrı `ibn` baba adlı `diğer oğlu`): görselde gerçekten ayrı baba adı ve eşkâl (`0.86–0.94`).

## 4. Hane-Bağlamlı JSON Eşleştirme

Tüm `hane_uyeleri`, eşkâl, lakap ve vukuat şerhi tek JSON'da verildiğinde:

### A. Ömerli Keşfi (`NFS.d 582 [1831] ↔ NFS.d 663 [1842]`, 25 çift, `17.917` token, `$0.00075`)

| 1831 (`NFS.d 582`) | 1842 (`NFS.d 663`) | Karar | `ayni_kisi` | `ayni_aile` | Yaş |
| :--- | :--- | :--- | :---: | :---: | :---: |
| `Mehmed b. Ahmed` (H6, 4) | `Mehmed` (H2, 15) | `ayni_kisi` | **0.98** | 0.94 | 1.93/2 |
| `İbrahim b. Mehmed` (H1, 76) | `İbrahim b. Mehmed` (H7, 90) | `ayni_kisi` | **0.91** | 0.94 | 1.16/2 |
| `Ahmed b. Mustafa` (H4, 10) | `Ahmed b. Mustafa` (H5, 20) | `ayni_kisi` | **0.90** | 0.95 | 1.68/2 |
| `Ahmed b. Osman` (H6, 40) | `Ahmed b. Osman` (H2, 48) | `ayni_kisi` | **0.87** | 0.93 | 0.86/2 |
| `Mustafa b. Mustafa` (H2, 50) | `Mustafa b. Mustafa[?]` (H8, 60) | `ayni_kisi` | **0.87** | 0.91 | 1.67/2 |
| *(Diğer 6 gerçek çift)* | *(aynı haneler)* | `ayni_kisi` | 0.46–0.74 | 0.76–0.95 | — |
| `Hüseyin b. İsmail` (H3, 15) | `Hüseyin b. Ali` (H4, 25) | `farkli_aile` | **0.08** | 0.20 | 0.47/2 |
| `Ahmed b. İbrahim` (H1, 25) | `Ahmed b. Osman` (H2, 48) | `farkli_aile` | **0.08** | 0.09 | 0.42/2 |
| *(Diğer 12 yanlış adaş)* | *(farklı baba/hane)* | `farkli_aile` | 0.01–0.08 | 0.05–0.33 | — |

Ayrım boşluğu: en düşük doğru **`0.46`** vs en yüksek yanlış **`0.08`** (**5,7×**, 0 FP, 0 FN).

### B. `ad_uyusmuyor` Denetimi (93 çift, `$0.00295`)

| Kaynak | Hedef | Karar | `ayni_kisi` | `ayni_aile` | Not |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `tmt4832` Fazlı b. Süleyman (1846) | `nfs663` Feyz[i] b. Süleyman (1842, 38) | `ayni_kisi` | **0.98** | 0.79 | Yazım/okuma varyantı |
| `nfs663` İbrahim b. Feyz[ullah] (1842) | `tmt4831` Kâhya[?] b. Feyzullah (1846) | `ayni_kisi` | **0.93** | 0.90 | Yalnız unvanla yazılı |
| `nfs663` Eyyûb b. Bekir (1842) | `tmt4831` Eyüp b. Bekir (1846) | `ayni_kisi` | **0.93** | 0.86 | İmla farkı |
| `nfs663` Ömer b. Ali[?/Osman?] (1842) | `tmt4867` Kethüda b. Osman (1846) | `ayni_kisi` | **0.89** | 0.67 | Köy kethüdası unvanı |
| `nfs663` Ahad?] b. Ahmed (1842) | `tmt4874` Abdülahad b. Ahmet (1846) | `ayni_kisi` | **0.76** | 0.66 | Kısaltılmış ad |
| `nfs9315` Osman b. Yakub (1858) | `tmt4832` Yakub b. Yakub (1846) | `ayni_aile_farkli_kisi` | 0.33 | **0.97** | Hane devri |
| `nfs663-hatibler-s8` | `tmt4867-hatibler-h110` | `farkli_aile` | **0.07** | 0.14 | Yanlış hane atfı |

### C. Kâtip Çelişkisi (`Çavuşlu`, 26 çift, `$0.00082`)
- `NFS.d 582` H8 `Oğlu Mustafa b. Süleyman` (8) ↔ `NFS.d 663` H19 `Mustafa b. Süleyman` (18): **`ayni_kisi = 0.70`**, **`ayni_aile = 0.94`**. `582` üzerinde kırmızı Z-çizgili `فوت ... ١٢٥٤` (1838 vefat) olmasına rağmen `1842`'de hayatta yazılmış.
- Ölen çocuğun adını alan yeni doğan 2 vaka: **`ayni_aile_farkli_kisi` (`0.92–0.95`)**.

### D. Temettuat ↔ Nüfus (170 çift, `$0.00528`) ve `≤ 5 km` Göç (22 çift, `$0.00075`)
- **Temettuat ↔ Nüfus:** `0.91–0.97` (`tmt4874` Ömer b. İbrahim ↔ `nfs663` s4: `0.96`; `tmt4867` Mehmed b. Süleyman ↔ `nfs663` s44: `0.92`; `tmt4867` Kara Köle oğlu ↔ `nfs663` s1–s2: `0.94–0.97`).
- **`≤ 5 km` Göç:** 21/22 adaş gürültüsü `0.01–0.06` ile elendi; yalnız `2.7 km`'deki tek aday (`0.40`) incelemeye çıktı.

## 5. Çalıştırma

Sıra: `LIQUID_API_KEY` → [scripts/verify_d1.py](../scripts/verify_d1.py) (`calibrate` → `crops --only-new` → `match`) + [scripts/crop_and_verify.py](../scripts/crop_and_verify.py) (`proofread --scores-json`). Tam komut şablonları: [README.md](../README.md) ve [veri-mimarisi-ve-dogrulama.md](../references/veri-mimarisi-ve-dogrulama.md) §5.
