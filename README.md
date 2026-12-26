# Osmanlı Soy Kütüğü, Paleografik Doğrulama ve Köy Tarihi Becerisi (`osmanli-soykutugu-skill`)

e-Devlet Alt-Üst Soy sınırını (1840–1905) şifre paylaşmadan aşarak **Devlet Arşivleri (BOA/BCA)** ve orijinal Osmanlıca defterlerden anne/baba soy kütüğünü ve köy tarihini **koordinatlı kırpıntılar, HTML proofread, `A/B/C/D` kanıt disiplini ve opsiyonel kalibre `d1.2-ultra` triyajıyla** 1500'lere indiren Agent Skill.

## Öne Çıkan Özellikler

1. **500 Yıllık Fon Merdiveni & Canlı Katalog:** `1450–1925` (`NFS.d`, `ML.VRD.TMT.d`, `A.{RSK.d`, `MŞH.ŞSC.d`, `MAD.d`, `TT.d`, `EV.d`, `BCA`, `MSB`), göçmen/mübadil rehberi ve WAF-korumalı (`≥ 1800 ms`, `HTTP 418`) [scripts/dab_helpers.js](./scripts/dab_helpers.js).
2. **Kanıt Disiplini (`A/B/C/D` + `[SÜLALE İZİ]`):** Koordinatlı kırpıntı olmadan `A`/`B` yok; belirsizlik `[?]`, düzeltme `~~eski~~ **yeni**`; 16.–17. yy. tahrirleri `[SÜLALE İZİ]`.
3. **Kalıcı Kırpıntı & HTML Proofread ([scripts/crop_and_verify.py](./scripts/crop_and_verify.py)):** CSV piksel koordinatları, kırmızı kutu `preview`, filtreli yan yana HTML doğrulama.
4. **Saha Kuralları:** `icmal` elemesi, yoklama `Hâne/Numro` köprüsü, `Kütük ≠ biyolojik`, homonim köy ayrımı, Doğu Arapça rakam (`٢/٣/٤/٥/٦`) tuzakları, `[CLAIM]` protokolü.
5. **Opsiyonel `d1.2-ultra` Triyaj ([scripts/verify_d1.py](./scripts/verify_d1.py)):** Sıfır ek bağımlılık, `--dry-run` maliyet tahmini.

## Gerçek Saha Kıyaslaması (`d1.2-ultra`)

29 gerçek defter (`BOA, NFS.d` + `ML.VRD.TMT.d`, 1831–1861) — ayrıntı: [benchmarks/d1-ultra-saha-sonuclari.md](./benchmarks/d1-ultra-saha-sonuclari.md).

| Alan | Kapsam | Sonuç | Maliyet |
| :--- | :--- | :--- | :---: |
| A/B *Yes-Bias* | 4 kırpıntı (`NFS.d 582`) | Ad ayrımı **`0.83` vs `0.03`**; `٤↔٣` rakam zaafı yakalandı | `$0.00004` |
| Kırpıntı Doğrulama | 29 defter · 826 kırpıntı | Okuma hataları (`Şayeste → Âişe bint Osman`, `Koçoğlu → Kocaali`) + 8 kesik kutu | `$0.01614` |
| Hane-Sınırı | `NFS.d 582 + 663` (314 kayıt) | **`311/314` (`%99,0`)**; 2 yaş çocuk parser hatası (`hane_basi_mi = 0.08`) yakalandı | `$0.00724` *(dahil)* |
| `1831 ↔ 1842` Keşif | Ömerli (25 çift) | **`11/11` `ayni_kisi` (`0.46–0.98`)**, **`14/14` `farkli_aile` (`0.01–0.08`)**, 0 FP | `$0.00075` |
| Uyuşmaz Atıf | 93 `ad_uyusmuyor` | Yazım/unvan (`Fazlı↔Feyz[i]: 0.98`, `Eyyûb↔Eyüp: 0.93`, `Ömer↔Kethüda: 0.89`) ve yanlış bağ (`0.07`) | `$0.00295` |
| Kâtip Çelişkisi | Çavuşlu (26 çift) | 1838 `fevt` şerhli çocuğun 1842'de yazılması + yeniden isim verme (`0.92–0.95`) | `$0.00082` |
| Temettuat & `≤ 5 km` | 170 + 22 çift | Tekil `ad+baba`: `0.91–0.97`; komşu adaş `21/22` elendi (`0.01–0.06`) | `$0.00603` |
| **Toplam** | **1.196 çağrı · 666.635 token** | **Tam üretim triyaj ve eşleştirme** | **`$0.028`** |

> **Mimari Ders:** `d1.2-ultra` dar kırpıntı ve hane-bağlamlı JSON'da keskindir; el yazısı Doğu Arapça yaş rakamlarında (`٤↔٣`) ve `960 px` tam çift-sayfa başlıkta zayıftır. Rakamlar `crop --zoom 2.5 --nearest` + büyük VLM/insan gözüyle doğrulanır.

## 500 Yıllık Merdiven

- **2026:** e-Devlet Alt-Üst Soy PDF (+ GEDCOM)
- **1905:** Sicill-i Nüfus Atîk/Esas (1881–1905) + İlçe Nüfus kayıt örneği
- **1846:** Temettuat (`ML.VRD.TMT.d`) & İmam-Muhtar (`A.{RSK.d`, 1835–38)
- **1831:** Nüfus & Yoklama (`NFS.d`, `Hâne/Numro` köprüsü)
- **1750:** Şer'iyye Sicilleri (`MŞH.ŞSC.d`, tereke/`bint`) & Evkaf (`EV.d`)
- **1642:** Avârız/Mukataa (`MAD.d`) & Mühimme (`A.{DVNSMHM.d`)
- **1500:** Tapu Tahrir (`TT.d` / `TK.GM.d`, `[SÜLALE İZİ]`)

## Kurulum

```bash
# Proje bazlı (Antigravity / Codex / Agent Skills — önerilen)
git clone https://github.com/alierguney1/osmanli-soykutugu-skill.git .agents/skills/devlet-arsivleri-soykutugu
# Genel (Antigravity)
git clone https://github.com/alierguney1/osmanli-soykutugu-skill.git ~/.gemini/config/skills/devlet-arsivleri-soykutugu
# Claude Code
git clone https://github.com/alierguney1/osmanli-soykutugu-skill.git ~/.claude/skills/devlet-arsivleri-soykutugu
# Görüntü bağımlılığı
pip install Pillow
```

**Canlı Katalog (opsiyonel Chrome DevTools MCP):** MCP yapılandırmasına ekleyin, Chrome'da `chrome://inspect/#remote-debugging` açın ve `https://katalog.devletarsivleri.gov.tr`'ye kendi e-Devlet oturumunuzla girin:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--autoConnect"]
    }
  }
}
```

## Hızlı Kullanım

```bash
# A. Envanter, bölme, kesit, önizleme ve HTML proofread (crop_and_verify.py)
python3 scripts/crop_and_verify.py inventory --input ./indirilenler --output ./calisma
python3 scripts/crop_and_verify.py split --image ./defter/NFS_00012.jpg --output ./seritler --bands
python3 scripts/crop_and_verify.py crop --image ./defter/NFS_00012.jpg --box 1200,850,1520,1040 --zoom 2.5 --nearest --output ./kesit.png
python3 scripts/crop_and_verify.py preview --image ./defter/NFS_00012.jpg 1200 850 320 190
python3 scripts/crop_and_verify.py proofread \
  --csv archive/kirpintilar/582.csv \
  --images-dir archive/documents/boa_nfs-d-582 \
  --crops-dir archive/kirpintilar/img/582 \
  --html-out data/derived/proofread/582.html

# B. Opsiyonel karar modeli triyajı (sıfır ek bağımlılık; LIQUID_API_KEY ya da NACE_API_KEY gerekli)
export LIQUID_API_KEY="liquid_..."   # veya: export NACE_API_KEY="nace_sk_..." --saglayici nace --model drex-max-v2.5
python3 scripts/verify_d1.py calibrate \
  --image archive/kirpintilar/img/582/nfs582-ornek-s1.jpg \
  --true-reading "ابراهیم بن محمد (İbrahim bin Mehmed)" \
  --false-reading "مصطفی بن علی (Mustafa bin Ali)" --dry-run
python3 scripts/verify_d1.py crops \
  --csv archive/kirpintilar/582.csv --crops-dir archive/kirpintilar/img/582 \
  --index-csv data/derived/kisi-dizini/kayitlar.csv \
  --out-json data/derived/proofread/d1_582.json \
  --out-md data/derived/proofread/d1_582.md --only-new --dry-run
python3 scripts/crop_and_verify.py proofread \
  --csv archive/kirpintilar/582.csv --images-dir archive/documents/boa_nfs-d-582 \
  --crops-dir archive/kirpintilar/img/582 \
  --index-csv data/derived/kisi-dizini/kayitlar.csv \
  --scores-json data/derived/proofread/d1_582.json \
  --html-out data/derived/proofread/582.html
python3 scripts/verify_d1.py match \
  --index-csv data/derived/kisi-dizini/kayitlar.csv \
  --doc1 "NFS.d 582" --doc2 "NFS.d 663" --village ornek_koy \
  --out-json data/derived/kisi-dizini/d1_match.json \
  --out-md data/derived/kisi-dizini/d1_match.md --dry-run
```

## Resmi Portallar

| Hizmet | Adres | Amaç |
| :--- | :--- | :--- |
| e-Devlet Alt-Üst Soy | https://www.turkiye.gov.tr/nvi-alt-ust-soy-bilgisi-sorgulama | Başlangıç PDF (`Cilt-Hane-Birey`). |
| e-Devlet İsim Denklik | https://www.turkiye.gov.tr/nvi-isim-denklik-belgesi-talep-ve-sorgulama | Göçmen/mübadil kayıtları. |
| DAB Katalog | https://katalog.devletarsivleri.gov.tr | `BOA` / `BCA` ücretsiz arama. |
| İSAM Kadı Sicilleri | https://kadisicilleri.org | Şer'iyye sicilleri / tereke. |
| MSB Şehit Bilgi | https://www.msb.gov.tr/SehitBilgiKapisi | 1877–1922 asker/şehit künyeleri. |
| TTK Tarih Çevirme | https://www.ttk.gov.tr/tarih-cevirme-kilavuzu/ | Hicrî/Rûmî/Milâdî tam çevrim. |
| YÖK / TKGM / VGM | https://tez.yok.gov.tr • https://parselsorgu.tkgm.gov.tr • https://www.vgm.gov.tr | Tezler (`C`), parsel, vakıf. |

## Paket Yapısı

- `SKILL.md` — Ana yönerge, altın kurallar, kırmızı bayraklar
- `README.md`, `LICENSE` (MIT)
- `benchmarks/d1-ultra-saha-sonuclari.md` — 29 defter / 826 kırpıntı / 370 çift saha metrikleri
- `references/` — `fon-kodlari-ve-paleografya-rehberi.md`, `gocmen-ve-mubadil-rehberi.md`, `veri-mimarisi-ve-dogrulama.md`
- `scripts/` — `dab_helpers.js` (WAF ≥1800ms), `crop_and_verify.py`, `verify_d1.py`
- `examples/ornek-kullanim-promptlari.md` — 5 hazır istem

## Atıf ve Lisans

Temel: MIT lisanslı [**`shnfatih-hash/devlet-arsivleri-soykutugu`**](https://github.com/shnfatih-hash/devlet-arsivleri-soykutugu) (`dab_helpers.js`, `gocmen-ve-mubadil-rehberi.md`, temel fon/paleografya çerçevesi, `crop_and_verify.py` `inventory/split/crop` çekirdeği) ve **Said Sürücü**'nün semineri. Eklenenler: kalıcı kırpıntı CSV + HTML `preview/proofread`, `A/B/C/D`, `[?]`, `Hâne/Numro` köprüleme, kişi dizini, homonim ayrımı, `verify_d1.py` + `benchmarks/`. Lisans: [MIT](./LICENSE).
