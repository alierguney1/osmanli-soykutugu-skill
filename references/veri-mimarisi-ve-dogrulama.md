# Veri Mimarisi, Kırpıntı Proofread ve Çapraz Doğrulama

Çok oturumlu, denetlenebilir soy kütüğü araştırma deposu standardı.

## 1. Depo Mimarisi

```text
proje-koku/
├── data/
│   ├── source/          # Salt-okunur ham girdiler (e-Devlet PDF, ham GEDCOM)
│   └── derived/         # Türev çıktılar (GEDCOM, kişi dizini CSV, proofread HTML, GeoJSON)
├── archive/
│   ├── documents/       # Orijinal belgeler (YYYY-MM-DD_kurum_kisa-aciklama/)
│   ├── transcriptions/  # Belge transkripsiyonları (aynı kök .md)
│   ├── kirpintilar/     # Koordinat CSV (<belge>.csv) + görseller (img/<belge>/)
│   └── requests/        # Başvuru/e-Satış kayıtları (kimlik/kart bilgisi ASLA yok)
├── research/
│   ├── people/          # Kişi kanıt dosyaları (<ad-soyad-dogumyili>.md)
│   ├── leads/           # Çelişkiler, açık ipuçları, defter öncelik haritası
│   └── log/             # Günlük (YYYY-MM-DD.md)
└── scripts/             # Ayrıştırma, kırpma, dizin, coğrafi analiz betikleri
```

**Bütünlük Kuralları:**
1. `data/source/` değişmez; yeni GEDCOM sürümü tarihli yeni dosya olarak `data/derived/`'a yazılır.
2. **Kütük ≠ biyolojik:** e-Devlet üvey/evlatlık bağı "anne/baba" gösterebilir. Biyolojik esas, kütük notta, vaka `research/leads/`'te.
3. Aynı ön adlı iki eş (ör. iki `Ayşe`/`Fatma`) veya ölen kardeşin adını alan çocuk ayrı kayıt tutulur.
4. Çelişki gizlenmez: birincil belge esas; eski değer notta ve `research/leads/`'te kalır.

## 2. Kalıcı Kırpıntı CSV ve HTML Proofread

**Şema (`archive/kirpintilar/<belge>.csv`):**

| Sütun | Açıklama |
| :--- | :--- |
| `kayit_id` | Benzersiz ID (ör. `nfs582-ornek_koy-s7`, `tmt4874-ornek_koy-h12`) |
| `kapsam` | `kayit` (tüm blok: eşkâl+ad+baba+yaş+şerh) veya `kelime` (tek kelime/rakam/şerh) |
| `etiket` | `kelime` için: `yas`, `ad`, `baba`, `lakap`, `serh`, `baslik` |
| `okuma` | Osmanlıca + Türkçe, **`[?]`** işaretli (transkripsiyonla birebir) |
| `goruntu`, `x`, `y`, `w`, `h` | Kaynak dosya + ham piksel (sol üst, genişlik, yükseklik) |
| `okuyan`, `tarih`, `not` | Ajan/kişi, `YYYY-MM-DD`, düzeltme notu |

**Kurallar:**
1. Her tam kayda 1 `kayit` satırı.
2. Her `[?]` kelime, yaş rakamı, tarih/vukuat şerhi ve bağa dayanak baba/lakap için `kelime` satırı.
3. Kenarda **20–40 px** pay bırak; yazmadan önce `python3 scripts/crop_and_verify.py preview --image <goruntu> <x> <y> <w> <h>` ile kırmızı çerçeveyi kontrol et.
4. Okuma sonunda `proofread --csv ... --images-dir ... --crops-dir ... --html-out ...` çalıştırıp yan yana kontrol et.
5. **Düzeltme izi:** Eski metin silinmez (`~~eski~~ **yeni**`; CSV `not`: `"eski okuma X düzeltildi"`).
6. Koordinatlı kırpıntısı olmayan okuma **`A`/`B`** dayanağı olamaz.

## 3. Transkripsiyon ve Kişi Dizini

- **Tablo:** `Sıra | Hâne | Kayıt | Sinn | ~Doğum | Sayfa | Vukuat/Şerh | Eşleşme`
- Ad+baba kalın (`**İsmail ibn Ali**`). Bölüm: `Karye-i **Köy Adı**` / `Der-Köy Adı`; eş-adlı köyler numaralanır (`Muradlar (I)`/`(II)`).
- Çapraz atıf (`663 Hâne 5 (Sıra 14)`) hedef transkripsiyondan doğrulanır; okunmadıysa `"hedef okunmadı"`.

**Türev Tablolar (`data/derived/kisi-dizini/`):**
- `kayitlar.csv` *(oto)*: `kayit_id`, `belge`, `yil_m`, `yerlesim_id`, `sira`, `hane`, `akrabalik`, `unvan`, `lakap`, `ad`, `baba_adi`, `baba_kaynagi`, `yas`, `tahmini_dogum`, `serh_vukuat`, `belirsiz`, `kaynak_dosya`, `kaynak_satir`. *(`baba_kaynagi`: açık `kayit` vs tahmin `cikarim_hane`/`cikarim_kardes` asla karışmaz.)*
- `kayit_baglantilari.csv` *(oto)*: `ad_uyumlu`, `ad_uyusmuyor`, `olumsuz_atif`, `hedef_bulunamadi`.
- `tutarlilik_raporu.md` *(oto)*: Sıra-düzeyi ad çelişkileri, `+ΔYıl` dışı yaş sapmaları, baba tutarsızlıkları.
- Elle: `belgeler.csv`, `okuma_kapsami.csv`, `aday_baglar.csv`, `karye_esadlari.csv`.

**Eşdeğer İsim Normalizasyonu (orijinal metin korunur):**
- `Mehmed↔Mehmet`, `Ahmed↔Ahmet`, `Mahmud↔Mahmut`, `Murad↔Murat`, `Halid↔Halit`, `Hâmid↔Hamit`, `Vahid↔Vahit`
- `Abdi↔Abdullah↔Abdurrahman` *(bağlamla)*, `Bekir↔Ebubekir`, `Feyzi↔Feyzullah`, `Veys↔Veysi↔Veyis`, `Eyyûb↔Eyüp`, `İsmâil↔İsmail`, `Süleymân↔Süleyman`, `Ömer↔Umar`
- **`Hasan` / `Hüseyin` (`حسن / حسين`):** Tek `ي` farkı; aday bayraklanır ama doğrudan birleştirilmez.

## 4. Homonim Köy Ayrımı ve `5 km` Havzası

1. Yalnız köy adına bakma: sayfa başındaki `tâbi-i ...` + komşu köy sırasını kontrol et.
2. `karye_esadlari.csv`: `belge + karye_ham → yerlesim_id`.
3. OpenStreetMap (`WGS84`) koordinatı + Haversine matrisi tut (sentetik koordinat yok); evlilik/güveyi/göç için **`≤ 5 km`** komşu köyleri öncelikli tara.

## 5. Opsiyonel Hibrit AI Doğrulama (`d1.2-ultra`)

`100+` kırpıntıda ikinci katman denetim için 4 zorunlu kural:
1. **A/B Yes-Bias Kalibrasyonu:** Aynı kırpıntıya doğru + yanlış okuma sorup ölç.
2. **Rakam (`٢/٣/٤/٥/٦`) Kuralı:** Küçük modeller `٤`'ü sistematik `٣`/`٢` okur. Yaş rakamı yalnız büyük VLM + `--nearest` 2×–3× + insan gözüyle doğrulanır; küçük model yaşta yalnız boş hücre/netlik için.
3. **Dar Kırpıntı + Hane JSON:** `~960 px` çift-sayfada başlık `~20 px` kaldığından başlık taraması başarısızdır (üst şerit kırp veya büyük VLM). Dar kayıt (`ad_ve_metin_uyumlu`, `hane_basi_mi`, `serh_var_mi`, `okunabilirlik`) ve tüm `hane_uyeleri`/eşkâl/şerhli JSON eşleştirme (`ayni_kisi` / `ayni_aile_farkli_kisi` / `farkli_aile`) çok keskindir.
4. **Triyaj Kovaları & Hane-Sınırı:** `🔴 Öncelikli (<0.50)`, `🟡 Gri Bölge (0.50–0.80)`, `🟢 Uyumlu (≥0.80)`. `hane_basi_mi` ↔ `akrabalik` çelişirse **`⚠️ Hane Uyuşmazı`** bayrağıyla HTML'de öne çıkar.

**Komutlar (`scripts/verify_d1.py`, sıfır ek bağımlılık, `LIQUID_API_KEY`, `$0.042 / 1M` girdi / çıktı ücretsiz; önce `--dry-run`):**

```bash
export LIQUID_API_KEY="liquid_..."
python3 scripts/verify_d1.py calibrate --image archive/kirpintilar/img/582/nfs582-ornek-s1.jpg --true-reading "ابراهیم بن محمد (İbrahim bin Mehmed)" --false-reading "مصطفی بن علی (Mustafa bin Ali)"
python3 scripts/verify_d1.py crops --csv archive/kirpintilar/582.csv --crops-dir archive/kirpintilar/img/582 --index-csv data/derived/kisi-dizini/kayitlar.csv --out-json data/derived/proofread/d1_582.json --out-md data/derived/proofread/d1_582.md --only-new --dry-run
python3 scripts/crop_and_verify.py proofread --csv archive/kirpintilar/582.csv --images-dir archive/documents/boa_nfs-d-582 --crops-dir archive/kirpintilar/img/582 --index-csv data/derived/kisi-dizini/kayitlar.csv --scores-json data/derived/proofread/d1_582.json --html-out data/derived/proofread/582.html
python3 scripts/verify_d1.py match --index-csv data/derived/kisi-dizini/kayitlar.csv --doc1 "NFS.d 582" --doc2 "NFS.d 663" --village ornek_koy --out-json data/derived/kisi-dizini/d1_match.json --out-md data/derived/kisi-dizini/d1_match.md --dry-run
```

## 6. Çok Oturumlu Çalışma (`[CLAIM]`)

1. `git pull --rebase` yap; `research/leads/` ve son `research/log/YYYY-MM-DD.md` içindeki aktif `[CLAIM / ÜZERİNDE ÇALIŞILIYOR]` kayıtlarını kontrol et.
2. Okumadan önce defter ve sayfa/köy aralığını `[CLAIM / ÜZERİNDE ÇALIŞILIYOR]` + oturum adı + tarih-saat ile transkripsiyon ve günlüğe yazıp pushla.
3. 1–2 köy / 5–10 sayfalık parçalarla bitir (`kırpıntı → HTML proofread → kişi dizini → tutarlılık`); sonunda `[TAMAMLANDI]` işaretle.
