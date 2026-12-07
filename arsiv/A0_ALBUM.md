# A0 · ALBÜM — harici hedef katmanı (v2 · uyum gerçeği eklendi)

> **Panolar setine ek katman; mühürlü P00–P10'u değiştirmez.** Format aynı: tek sayı kaynağı · süre yazılmaz · mühür.
> **v2 ilkesi: Rehber %100 uygulanmak için değil, SAPMAYI YÖNETMEK için var.**
> Senin kuralın: "süre yazılan set çiğneniyor; süre yazılmayan set yaşıyor." Bu dosyanın yeni kuralı: **"%100'e uymaya çalışan set de çiğneniyor; sapmayı yazan set yaşıyor."**

---

## A0.1 FARKINDALIK — desenin (bu 5 satırı bir kez oku, sonra unut)

1. **Döngü:** sistem kurarsın (mükemmel) → %70 uygularsın → "tam yapamıyorum" diye soğursun → sistem çöker → "yapamadım" → bırakma cümlesi. **Eylül ultimatomu bu döngünün son cümlesi.** Bırakma tehdidi değil, ölçütleştirilmiş hedef: *"30 Eylül'de N parçadan M'si kapıyı geçtiyse süreç çalışıyor demektir."*
2. **Kaynak (kitapların diliyle):** 7 = "kimsenin sözünü dinlemez, kendi bildiğini yapar ve sorgular" · 9 = "ilgisi dağıldığında bırakır" · 8 = "kurban rolü". Üçü birden = bugünün hali. Bunlar karakter suçlaması değil, **risk haritası**: nerede düşeceğini biliyorsun, o noktaya barikat kuruyorsun.
3. **Uymaman maliyetli değil; SÜSSÜZ sapmanın maliyeti var.** P00'daki "mühür + açık onay + gerekçe" zaten bunun için: sistem sapmayı cezalandırmaz, **kayda geçirir.**
4. **Tek metrik:** *"sapınca kaç gün içinde döndüm."* Gerisi (kaç parça, kaç saat, yüzde kaç uyum) bu metriğin yanında gürültü.
5. **Rehber harita, yolculuk değil.** P00–P10 tamamı bir referans kütüphanesidir; içinden A-kademe kural geçer (aşağıda), gerisi "istediğin an açılır".

---

## A0.2 UYUM KADEMELERİ — neye uymak zorundasın, neye değilsin

### A-KADEME — 5 kural. Bunlar "uymasan da DÖNERSİN" kuralları (tek zorunluluk dönmek)

| # | Kural | Neden (risk) | Ne kadar sürer |
|---|---|---|---|
| A1 | **Ham vokal yedeği** — her oturum sonunda `_RAW_VOX/` + 1 kopya | Veri kaybı = tek geri dönüşü olmayan risk | 2 dk |
| A2 | **Vokal = senin kaydın** (AI vokal yok — P00 kimliği) | Kimlik kararı; 3 "devredilemez insan" kuralının çekirdeği | zaten öyle |
| A3 | **Yayın öncesi P07 kontrolü** (lisans · ISRC · metadata) | Platform/yasal risk — yayın ANINDA, üretimde değil | 20 dk/ay |
| A4 | **Yeni alım: 0** | Para kuralı (P00) | 0 |
| A5 | **Sapma yazılır** — atlanan her kapı/kural için `sorgu_kaydi.md`'ye 1 satır | FARKINDALIK ölçütü bu; sessiz sapma = döngünün başlangıcı | 1 dk |

### B-KADEME — kalite (yaparsan iyi, yapmazsan parça çıkar)
Gain staging · 7 insert vokal zinciri · sidechain · LUFS hedefleri · K361 kalibrasyonu. **Bir seansın tamamını yutarsa o seans A1'i yapman yeter.**

### C-KADEME — referans (sadece "açılır")
P03'ün 12 maddelik tam kapısı · P04'ün 5 geçişi · P08 temizlik · P09/P10 kurulum testleri. **Bunlar sınav değil, sözlük.**

### MİNİ KAPI — her parçada ZORUNLU 3 (12'lik kapının yerine)
1. **Ham kayıt + yedek** (A1)
2. **Referans dinleme:** telefon hoparlörü + K361 — "duyulur fark var mı?" (P10 Test-1'in 2 dakikalık özü)
3. **Çıktı paketi:** `Master_Stream` + `Instrumental` (P07 §7.1'in alt kümesi)
> 12 maddelik tam kapı duruyor; "bu parçada tamamını uygulayacağım" dersen açarsın. Zorunlu olan 3.

---

## A0.3 Tek sayı kaynağı (P00 mantığı — çelişkide bu kazanır)

| Sayı | Değer | Not |
|---|---|---|
| **Teslim tarihi** | **30 Eylül 2027** | Setin TEK zaman sayısı. Başka yerde tarih/hafta yok. |
| Parça sayısı | **N = ___** (8 / 10 / 12 — bu hafta karar ver) | A0'a yazılan kazanır; değişim = açık onay + gerekçe. |
| **İlerleme** | **kapı sayısı** (N × mini kapı 3) | Yüzde, saat, takvim YOK. |
| Tek metrik | **sapma→dönüş süresi** | A5 satırlarından ölçülür. |

## A0.4 Akış (mevcut panolar)

```
A0 parça listesi (N)
 └─ her parça: 02 KAYIT → [MİNİ KAPI 3] → 05 MASTER (hızlı) → 07 YAYIN
                 └─ tam kapı istenirse: 03 (12 madde) → 04 → 05 → 07 (P07 §7.1 "Albümse: DDP/ + ISRC")
 └─ albüm tamam: sıra kararı (tek oturum, mühür) + P07 §7.2–7.5
```
**Albüm seviyesinde tek oturumluk kararlar:** dizilim · tema/ad · kapak+tarih+distribütör · **albüm mühürü: 30.08.2027** (revize penceresi) · Hook/Groove/Kimlik = insan (P00'dan).

## A0.5 Sorgu kuralı (senin desenin için)

1. "Acaba…"lar karar anında değil **`sorgu_kaydi.md`**'ye 1 satır.
2. Haftada 1 kez açılır (Utarit saati önerilir). **Kaçırırsan ertesi hafta çift oturum YOK — kaldığın yerden devam.** (Kaçırma = yeni sapma; o da yazılır, A5.)
3. Kapanmayan sorgu `arsiv/`'e — "geçmiş karar için kullanılmıyor" (OKU_BENİ).
4. Kriz anında çapa: **el-Vekîl (#53)** — teslim (havas cetveli §4).

## A0.6 Havas çapaları (asgari 1 — gerisi bonus)

| Asgari | Bonus |
|---|---|
| **Her Cuma "Ya Allâh" 100×** (Havvâsi s.7 — "istiğna ettiği şeye nail olur") | Parça başlangıcı Zühal saati · çıkış Cuma Zühre saati · el-Bâsıt 72 (yayın haftası) · el-Kaviyy 116 (ağır haftalar) |

## A0.7 Zaman penceresi — bağlam, takvim değil

- **Haziran 2027 →** Jüpiter 7. ev (Başak): dağıtım/ortaklık penceresi (P07 distribütör işleri).
- **Ağustos–Eylül 2027:** Satürn (Koç ~24°) natal Güneş-Satürn'üne (Kova 21–24°) **üçgen** — "emek kilitlenir" periyodu.
- **30.09.2027 baskı değil, destekli teslim penceresi.** (±1-2°, yaklaşık efemeris.)

## A0.8 Yasaklar

| Yasak | Yerine |
|---|---|
| "%100 uymalıyım" düşüncesi | A-kademe 5 + mini kapı 3; gerisi referans |
| Sessiz sapma | A5: 1 satır yaz, dön |
| Mühürlü kararı gerekçesiz açmak | sorgu_kaydi → haftalık oturum |
| Albüme sonradan parça ekleme | A0.3'teki N |
| Yeni ekipman bahanesi | P00: "Yeni alım: 0" |
| Ultimatom cümlesi ("yapamazsam bırakırım") | "M/N kapı geçti" cümlesi (A0.1 madde 1) |

## A0.9 BU HAFTA — 3 şey (toplam ~1 saat)

1. **N'yi yaz** (A0.3): 8 / 10 / 12 — bu tek karar, diğer her şey buna bağlanır.
2. **`sorgu_kaydi.md` aç** (5 satır şablon yeter) + ilk A5 satırını yaz: "bugüne kadar hangi kapılar sessizce atlandı" — farkındalık burada doğar.
3. **İlk mini kapıyı dene:** ne olursa olsun bir parçada 3 maddeyi (yedek · referans dinleme · çıktı paketi) tamamla. 12'nin %100'ü değil, 3'ün %100'ü.

---
*A0 v2 · tek zaman sayısı: 30.09.2027 · tek metrik: sapma→dönüş · A-kademe 5 · mini kapı 3 · mühür: 30.08.2027 · para: 0*
