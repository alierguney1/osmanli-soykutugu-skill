# Hazır Kullanım İstemleri (Prompt Şablonları)

Aşamanıza göre kopyalayıp ajanınıza (Antigravity, Claude Code, Codex, Cursor vb.) verin.

## 1. Başlangıç: e-Devlet PDF + Canlı Katalog (`Chrome DevTools MCP`)

```markdown
e-Devlet "Alt-Üst Soy Bilgisi" belgemi ekledim; Chrome'da `chrome://inspect/#remote-debugging` açık ve `https://katalog.devletarsivleri.gov.tr` oturumum aktif. (Bilinen lakap/notlar: [...])
`devlet-arsivleri-soykutugu` becerisiyle:
1. **Kütük Duvarı:** Baba ve anne için en eski atalar, Cilt–Hane–Birey, Hicrî/Rûmî çevrim, kütük/üvey riski, eski köy adı ve `Eyâlet → Sancak → Kazâ → Nâhiye/Dîvân` zincirini çıkar.
2. **Önce Fihrist Taraması (1880 → 1500):** `NFS.d`, `ML.VRD.TMT.d`, `A.{RSK.d`, `MŞH.ŞSC.d`, `MAD.d`, `TT.d / TK.GM.d` tara; `icmal` ele. WAF (`HTTP 418`) için sıralı `≥1800 ms` git, önce fihrist (`Mi=1..5`) + `Poz (Mi) ≠ Varak (vr.)` ofsetini bul.
3. **Çıktı:** Şüpheli harf/rakamı `[?]` işaretle (filigranlı en fazla `C/D`). `Arşiv | Fon Kodu | Defter No | Tarih | Varak & Poz (Mi) | İçerik` tablosu ver.
```

## 2. İndirilmiş `.zip / .jpg` Defterlerden Kırpıntılı Tam Okuma

```markdown
İndirdiğim filigransız `.zip / .jpg` defter sayfalarını çalışma klasörüne koydum.
`devlet-arsivleri-soykutugu` ve `python3 scripts/crop_and_verify.py` ile:
1. `inventory` çıkar; fihrist/örneklemeyle yalnız hedef köy pozlarını bul (brute-force yok).
2. Başlıkta `Karye-i ... tâbi-i ...` ve komşu köy sırasını doğrula (homonim ayrımı); `split --bands` (`R`/`L`) yap.
3. Hedef köydeki tüm haneleri oku (yan kol, amca/kardeş, şerhler). Belirsiz harf/kelime/rakamı `[?]` + alternatifle yaz; Doğu Arapça yaş rakamlarını (`٢/٣/٤/٥/٦`) `crop --zoom 2.5 --nearest` ile doğrula.
4. Her kayda `kayit`, her `[?]` / yaş / şerh / baba-lakap dayanağına `kelime` satırını CSV'ye işle (`preview` → `proofread` HTML → yan yana kontrol).
5. `+ΔYıl` ve `Hâne/Numro` köprüsünü denetleyip `A/B/C/D` (+ 16.–17. yy. `[SÜLALE İZİ]`) raporla.
```

## 3. Çok Oturumlu Depo ve Tutarlılık Denetimi

```markdown
Bu klasörü `references/veri-mimarisi-ve-dogrulama.md` standardına göre düzenle:
1. `data/source/` (ham PDF/GEDCOM), `data/derived/` (`proofread/`, `kisi-dizini/`), `archive/` (`documents/`, `transcriptions/`, `kirpintilar/`, `requests/`), `research/` (`people/`, `leads/`, `log/`) kur.
2. Her defter için transkripsiyon tablosu, koordinat CSV ve HTML proofread üret; düzeltmelerde `~~eski~~ **yeni**` koru.
3. Kütük ≠ biyolojik ve defterler arası çelişkileri `research/leads/` altında tut; oturum sonunda `research/log/YYYY-MM-DD.md` güncelle.
```

## 4. Göçmen ve Mübadil Aile Taraması

```markdown
Atalarımız [Selanik / Drama / Girit / Bulgaristan-Tuna / Üsküp / Kafkasya vb.]'dan [İl / İlçe / Köy]'e iskân edildi. e-Devlet Alt-Üst Soy (+ varsa İsim Denklik) ekli; `https://katalog.devletarsivleri.gov.tr` oturumum açık.
`references/gocmen-ve-mubadil-rehberi.md` izleyerek:
1. 1923–1925 mübadelesiyse `BCA 130-16-13-2` (*Tasfiye Talepnameleri*) & `272` (*Toprak İskân*); 93 Harbi / Balkan Harbi / Kafkas göçüyse `DH.SN..THR.`, `DH.İ.UM`, `DH.MKT.`, `Y..PRK.KOM.`, `A.}MKT.NZD.` fonlarında sıralı (`≥1800 ms`) tara.
2. Geldikleri kaza/köyü netleştirince **1830–1875 Balkan/Adalar `NFS.d` ve 1845 `ML.VRD.TMT.d`** defterlerinde ara; icmal ele, tam poz (`Mi`) aralığını ver.
```

## 5. Final Çıktı: Web Soy Atlası veya *Ortsgeschichte* Monografi

```markdown
Doğrulanmış (`A/B`, kırpıntılı) transkripsiyon, kişi dizini ve kırpıntı görselleriyle:
- [A — Monografi]: *Ortsgeschichte* disipliniyle baskıya hazır HTML/PDF köy-aile kitabı; her olay tam arşiv künyeli, 16.–17. yy. `[SÜLALE İZİ]` ayrı, kırpıntılar levha halinde.
- [B — İnteraktif Atlas]: Sıfır-derlemeli statik HTML/CSS/JS; doğrulanmış OSM koordinatlı harita, etkileşimli şecere, kırpıntı büyüteci, çelişki günlüğü, yaşayanlar için varsayılan gizlilik maskesi.
```
