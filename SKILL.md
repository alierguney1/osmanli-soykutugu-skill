---
name: devlet-arsivleri-soykutugu
description: >-
  Use when researching Turkish or Ottoman genealogy (soy ağacı, soy kütüğü,
  ata kaydı, eski köy adı, mübadil/muhacir) using e-Devlet Alt-Üst Soy PDFs,
  Devlet Arşivleri (BOA/BCA) catalogs, or Ottoman manuscript registers
  (NFS.d, ML.VRD.TMT.d, MŞH.ŞSC.d, A.{RSK.d, MAD.d, TT.d, TK.GM.d), or when
  transcribing, cropping, and verifying Ottoman archival images.
---

# Devlet Arşivleri Soy Kütüğü, Paleografik Doğrulama ve Köy Tarihi Becerisi

e-Devlet Alt-Üst Soy sınırını ("Kütük Duvarı", 1881–1905) aşarak `https://katalog.devletarsivleri.gov.tr` ve filigransız defter görüntüleri üzerinden anne/baba soy kütüğünü ve köy tarihini 16. yy.'a kadar koordinatlı kırpıntı kanıtıyla araştırır. *(Temel: Said Sürücü semineri & [`shnfatih-hash/devlet-arsivleri-soykutugu`](https://github.com/shnfatih-hash/devlet-arsivleri-soykutugu); genişletme: kırpıntı proofread & `d1.2-ultra` doğrulama.)*

> **Öncelik:** Depodaki `CLAUDE.md` / `AGENTS.md` yolları ve kuralları bu beceriyi ezer.

### Kaynaklar (İhtiyaçta Yükle)
- Fonlar, icmal uyarısı, `Hâne/Numro` köprüsü, takvim, varyantlar, rakam tuzakları, sözlük: [references/fon-kodlari-ve-paleografya-rehberi.md](./references/fon-kodlari-ve-paleografya-rehberi.md)
- Göçmen / mübadil (Balkanlar, Adalar, Girit, Kırım, Kafkasya): [references/gocmen-ve-mubadil-rehberi.md](./references/gocmen-ve-mubadil-rehberi.md)
- Depo şeması, kırpıntı CSV/HTML, kişi dizini, homonim ayrımı, `d1.2-ultra` kalibrasyonu, `[CLAIM]`: [references/veri-mimarisi-ve-dogrulama.md](./references/veri-mimarisi-ve-dogrulama.md)
- WAF-korumalı katalog (`Chrome DevTools MCP`): [scripts/dab_helpers.js](./scripts/dab_helpers.js)
- Varak/şerit bölme, 1:1 kesit, kırmızı kutu önizleme, HTML proofread: `python3 scripts/crop_and_verify.py --help` ([scripts/crop_and_verify.py](./scripts/crop_and_verify.py))
- Opsiyonel `d1.2-ultra` triyaj & hane eşleştirme (yalnız `LIQUID_API_KEY` varsa): `python3 scripts/verify_d1.py --help` ([scripts/verify_d1.py](./scripts/verify_d1.py))
- Hazır istemler: [examples/ornek-kullanim-promptlari.md](./examples/ornek-kullanim-promptlari.md)

## Zorunlu Altın Kurallar

Süre baskısı veya önizleme kolaylığı bu kuralları askıya almaz.

1. **Kanıt Seviyesi ve Kırpıntı Eşiği:**
   - **A:** Birincil belge doğrudan ilişkiyi söyler (nüfus/yoklama ad+baba+hane veya şer'iyye terekesi) + koordinatlı kırpıntı.
   - **B:** Birincil belge var, bağ dolaylı (aynı hane, `+ΔYıl` yaş, komşu kayıt) + koordinatlı kırpıntı.
   - **C:** İkincil kaynak (tez, kitap, aile anlatısı) veya kırpıntısız/filigranlı ön okuma.
   - **D:** Tahmin / doğrulanmamış aday.
   - **`[SÜLALE İZİ]`** *(kan bağı değil)*: 15.–17. yy. (`TT.d`, `MAD.d`) aynı köy/ad/lakap — ara kuşaklar belgelenmeden `A`/`B` bağ kurulamaz.
   - Koordinatlı 1:1 kırpıntısı olmayan okuma **`A`/`B`** dayanağı olamaz.
2. **`[?]` ve İzli Düzeltme (Sıfır Uydurma):** Emin olunmayan her kelime, harf, hece, nokta ve rakam `[?]` + alternatifle yazılır (`Kös[e]ler[?]`, `45[?]/43[?]`, `Hüseyin[?/Hasan?]`, `filigran[?]`). Düzeltmede eski okuma silinmez: transkripsiyonda `~~eski~~ **yeni**`, CSV `not` sütununda açıklama. Filigranlı önizlemeden kesin okuma yapılmaz.
3. **Ham Veri, Kütük ≠ Biyolojik, Çelişki:** `data/source/` salt-okunurdur; türev `data/derived/` altına. e-Devlet kütüğü üvey/evlatlık bağı ana-baba gösterebilir: biyolojik bağ esas, kütük notta, çelişki `research/leads/`'te. Aynı ön adlı iki eş asla birleştirilmez.
4. **Gizlilik, Giriş ve WAF (`HTTP 418`):** T.C. no / e-Devlet şifresi asla istenmez; yaşayan verisi dış servise gereksiz gönderilmez. Giriş/zaman aşımı/CAPTCHA'da dur, kullanıcı tamamlasın. `BelgeGoster.aspx`'e asla paralel (`Promise.all`) istek atma; yalnız sıralı **`≥ 1800 ms`**. `HTTP 418`'de çekimi derhal durdur.
5. **Brute-Force Yok, Hedef Köy Tam Okunur:** Katalogda önce **icmal** (isimsiz) defteri ele; fihrist (`Mi=1..5`) / örneklemeyle **`Poz (Mi) ≠ Varak (vr.)`** ofsetini bulup yalnız hedef pozları al. Okumada ilgisiz köyleri baştan sona tarama (1–2 köy/parça ilerle), ama **hedef köyde tüm haneleri** (amca, kardeş, yan kol) oku.
6. **`[CLAIM]`:** Çok oturumlu çalışmada başlamadan önce aralığı `[CLAIM / ÜZERİNDE ÇALIŞILIYOR]` ile işaretle (bkz. [veri-mimarisi-ve-dogrulama.md](./references/veri-mimarisi-ve-dogrulama.md) §6).

## Çalışma Modları

- **Mod A — Canlı Katalog (`Chrome DevTools MCP`):** Kullanıcının `chrome://inspect/#remote-debugging` ile açıp e-Devlet'le girdiği `katalog.devletarsivleri.gov.tr` sekmesine bağlan; `scripts/dab_helpers.js` ile sıralı (`≥1800 ms`) arama ve fihrist (`Mi=1..5`) taraması yap. *(Büyük sayfada `take_screenshot` zaman aşımı riskine karşı `<canvas>` `toDataURL` tercih et.)*
- **Mod B — Yerel `.zip / .jpg`:** `scripts/crop_and_verify.py` ile `inventory` → `split --bands` → `preview` → koordinat CSV → `proofread` HTML.

## 4 Adımlı Akış

### Adım 1: Kütük Duvarı ve 4 İpucu (Baba & Anne Ayrı)
e-Devlet PDF (+ varsa GEDCOM)'den çıkar:
1. **Eski köy adı + Osmanlıca varyantlar** (`k/g/ğ`, `t/d`, `b/p`, `c/ç`, ünlü düşmesi).
2. **1934 öncesi lakaplar** (`...oğlu`, `...zâde`, `...uşağı`, meslek); kadında eş soyadı & üvey/kütük farkı.
3. **En eski atalar + takvim çevrimi:** 1881–1905 öncesi ölenler yalnız çocuğun "Baba Adı" sütunundadır; Milâdî → Hicrî/Rûmî çevirip 1831–1846 beklenen yaşını hesapla.
4. **İdari zincir (`Eyâlet → Sancak → Kazâ → Nâhiye / Dîvân`) ve homonim köy riski** (aynı kazada/divanda eş-adlı köyler).
   - *Balkanlar/Adalar/Girit/Kırım/Kafkasya göçmeni/mübadilse:* [gocmen-ve-mubadil-rehberi.md](./references/gocmen-ve-mubadil-rehberi.md) (`İsim Denklik`, `BCA 130-16-13-2`, `DH.SN..THR.`, 1830–1875 Rumeli `NFS.d`).

### Adım 2: 500 Yıllık Merdiven & Önce Fihrist
1. **1881–1905:** Sicill-i Nüfus Atîk/Esas (e-Devlet + İlçe Nüfus Cilt-Hane-Birey)
2. **1830–1880 (`BOA, NFS.d`):** Esas + 6 aylık/yıllık Yoklama *(kırmızı `Hâne/Numro` = önceki esas deftere köprü)*
3. **1835–1846 (`BOA, A.{RSK.d`, `ML.VRD.TMT.d`):** İmam-Muhtar (1835–38) & Temettuat (1844–46)
4. **1450–1924 (`BOA, MŞH.ŞSC.d` / `kadisicilleri.org`, `EV.d`):** Kadı sicilleri (**tereke** = kadın atalar/`bint`) & vakıf
5. **1600–1750 (`BOA, MAD.d`, `A.{DVNSMHM.d`):** 1642 Avârız, aşiret/mukataa, Mühimme
6. **1450–1600 (`BOA, TT.d`, `TK.GM.d`):** Mufassal Tapu Tahrir *(+ 1877–1922 askerî: MSB Şehit Bilgi Kapısı)*

İcmal ele → fihrist (`Mi=1..5`) + `Poz ≠ Varak` ofsetini doğrula → yalnız hedef poz aralığını listele.

### Adım 3: Kırpıntılı Okuma & Çapraz Doğrulama
1. `split --image <img.jpg> --output <out> --bands` (`R` = ön/a, `L` = arka/b). Her sayfa başında `Karye-i ... tâbi-i ...` ve komşu köy sırasını kontrol et (homonim önlemi).
2. Şüpheli nokta/harf ve **Doğu Arapça yaş rakamları (`٢/٣/٤/٥/٦`)** için `crop --zoom 2.5 --nearest` al *(küçük/karar modellerine el yazısı rakamda güvenme — [fon-kodlari-ve-paleografya-rehberi.md](./references/fon-kodlari-ve-paleografya-rehberi.md) §4)*.
3. Her tam kayda `kayit`, her `[?]` kelime / yaş / şerh / baba-lakap dayanağına `kelime` satırı yaz (`preview` → `proofread` → teslim öncesi görselle yan yana kontrol). `LIQUID_API_KEY` varsa `verify_d1.py` (`crops --only-new`, `match`) + `--scores-json` rozetlerini HTML'ye işle (bkz. [veri-mimarisi-ve-dogrulama.md](./references/veri-mimarisi-ve-dogrulama.md) §5).
4. **Kuşak & köprü:** `+ΔYıl` tutarlılığı (`±2–3` yıl yuvarlama); yoklama `Hâne/Numro`'yu önceki defterde doğrula (hedef okunmadıysa `"hedef okunmadı"` yaz); kardeş/amca/torun, yeniden isim verme ve `≤ 5 km` komşu köy/güveyi akışını izle.

### Adım 4: Çıktılar ve Zorunlu Rapor Bölümleri
- Proje deposu yolları: `archive/transcriptions/`, `archive/kirpintilar/`, `data/derived/proofread/`, `data/derived/kisi-dizini/`, `research/people/`, `research/leads/`, `research/log/`.
- Kullanıcı özet raporu (4 zorunlu bölüm):
  1. **Soy Kütüğü Sentezi (Baba & Anne Ayrı):** Kuşak şeması, Osmanlıca imla, `[?]`, kanıt seviyesi (`A/B/C/D`, `[SÜLALE İZİ]`).
  2. **Köy Tarihçesi:** Eski ad, idari zincir, homonim ayrımları, kaynaklı demografik/mali tablo.
  3. **Çelişkiler ve Açık İpuçları:** Kütük vs. biyolojik, yaş/okuma sapmaları, doğrulama yolu.
  4. **Arşiv Künyesi Tablosu:** `Arşiv | Fon Kodu | Defter No | Tarih (H/R & M) | Varak & Poz (Mi) | İçerik / Kırpıntı`.
- *(Opsiyonel)* İnteraktif Web Soy Atlası (harita + şecere + kırpıntı büyüteci + gizlilik maskesi) veya *Ortsgeschichte* HTML/PDF monografi.

## Kırmızı Bayraklar

| Hata / Bahane | Zorunlu Tepki |
| :--- | :--- |
| Paralel `fetch` (`BelgeGoster.aspx`) | **DUR.** `HTTP 418` yer. Sıralı `≥ 1800 ms` + önce `Mi=1..5` fihrist. |
| 350 sayfa baştan sona okuma | **DUR.** İcmal ele; fihrist/ikili aramayla hedef poz aralığını bul. |
| Filigranlı/kırpıntısız okumaya `A`/`B` yazma | **DUR.** En fazla `C`/`D`; `45[?]/43[?]` işaretle, filigransız 1:1 kırpıntı + `proofread` ile teyit et. |
| Yalnız köy adı tuttu diye eşleştirme | **DUR.** `tâbi-i ...` + komşu köy sırasını kontrol et (homonim riski). |
| e-Devlet üvey kaydını biyolojik yazma | **DUR.** Biyolojik esas, kütük notta, çelişki `research/leads/`'te. |
| 1584 `TT.d` lakabını doğrudan dede bağlama | **DUR.** Ara kuşak yoksa yalnız `[SÜLALE İZİ]`. |
| Küçük model / OCR yaşına güvenme | **DUR.** `٤` sıkça `٣` okunur; `--nearest` 2×–3× kesitle doğrula. |
