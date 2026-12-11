# Sahne akışı: tane tane, nereden nereye (14:00)

Bu sürümde **öğrenciler kendi ürünlerini kendi AI ajanlarıyla yapıyor**. Sen bir kez gösteriyorsun, sonra onlar yapıyor.

Sunum dosyası: `sunum/Fikirden_Ureune.pptx` (27 slayt görünür, 20 gizli, silinmedi).
Ekrandaki numara **1, 2, 3, 4, 7, 8, 9...** diye atlar, normal.

## 0. Hazırlık (13:15–13:50)

**Üç pencere, Alt+Tab ile geç:**

| # | Pencere | Hazır hâli |
|---|---|---|
| 1 | Sunum | Slayt 1'de. Slayt gösterisini yansıtmadan hemen önce F5 ile başlat. |
| 2 | Tarayıcı | `sadikbilal.github.io/algoritma-programlama-ayzek/urun-tuvali.html`. Önce **Örnek doldur** de, çalıştığını gör, sonra **Hepsini temizle**. |
| 3 | Terminal | Öğrencilerle **aynı klasör**: `ogrenci_paketi.zip`'i Masaüstü'ne çıkar, terminalde `cd Masaüstü/ogrenci_paketi`. Yazı tipi büyük (Ctrl + artı). |

**Dört kontrol:**
1. Kendi ajanın açılıyor mu? (`agy` / `claude` / `codex`)
2. Paket klasöründe: `python analiz.py veri/yorumlar.csv` → **62 / 28 / 10**.
3. Yansıtma çalışıyor mu?
4. Telefonla QR sayfasını aç, 2. adımda ajan seçeneklerini gör.

---

## 1. Açılış: 14:00–14:10

| Slayt | Ne yaparsın |
|---|---|
| **1 → 2** | Giriş sırasında slayt 2 (QR) açık. "Python ve ajanını kontrol edenler hazır." Ajanı olmayanlara: "Yanındakiyle ikili." |
| **3** | "Kod yazmak ürün üretmek değildir." Dur. "AI kodu saniyeler içinde yazıyor. Peki ürünü kim çıkarıyor?" |
| **4** | BUG-01..05'i oku, her birinde el kaldırt. |
| **7** | 7 aşamalı harita. "Başı ve sonu sende, ortasını AI hızlandırır." |
| **8** | Rota. "Bugün **iki atölye** var, ikisinde de siz yapıyorsunuz. Sonunda kendi ürününüzün çalışan ilk sürümü ekranınızda olacak." |

## 2. Problem ve MVP: 14:10–14:22

| Slayt | Ne yaparsın |
|---|---|
| **9** | Bölüm 01. "Ürün, bir problemin çözümüdür." |
| **11** | A / B / C oylaması. "B'yi iyi yapan ne?" (kim + durum + sayı) |
| **12** | 4 boşluk: KİM, DURUM, PROBLEM, SONUÇ. |
| **13** | Kötü → daha iyi → iyi. "10 saniyede anlaşılıyor mu?" |
| **15** | MVP: kaykay, araba değil. |
| **16** | İçerde / sonra. "Senin projende hangisi sonra?" |

## 3. ATÖLYE 1: tuval (14:22–14:35)

1. **Slayt 19** (13:00 sayacı).
2. **Alt+Tab → tarayıcı (tuval)**. Adresi söyle/tahtaya yaz: `sadikbilal.github.io/algoritma-programlama-ayzek` → "Ürün tuvalini aç".
3. İkili çalışsınlar: biri yazar, diğeri "neden?" diye sorar.
4. Masaları gezerken sor: "Problemde sayı var mı? MVP tek cümle mi? Kimin derdi?"
5. 2–3 ikili cümlesini sesli okusun. **Sunuma dön.**

**Önemli:** Ürünleri **küçük ve Python ile yapılabilir** olsun. "Mobil uygulama", "web sitesi" yazanlara: "MVP'yi terminalde çalışan bir programa indirge."

## 4. Plan: 14:35–14:40

| Slayt | Ne yaparsın |
|---|---|
| **22** | İyi görev: tek cümle, tek çıktı. |
| **23** | Büyük görev → 5 küçük görev, her birinde test. |
| **Alt+Tab → tuval** | 2 dk: backlog'a 5 görev yazsınlar. **Sunuma dön.** |

## 5. Mola: 14:40–14:45

**Slayt 24.** Bu sırada terminalde ajanı aç. Tuvalde **Örnek doldur** de.

## 6. Demo: 14:45–14:50 (5 dk, öğrenciler sadece izler)

| Slayt | Ne yaparsın |
|---|---|
| **28** | İyi istek: Görev, Girdi, Çıktı, Kısıt, Bitti. Üç kural: tek görev, önce plan, kabul ölçütü. |
| **32** | Demo. **Alt+Tab → tuval:** "AI brief'ini kopyala". **→ terminal:** ajanı aç, yapıştır, sona ekle "Önce plan yaz, ben onaylamadan kod yazma." Planı sesli oku, onayla, 1. görevi yazdır, çalıştır. |

**Ajan açılmazsa:** `python analiz.py veri/yorumlar.csv` çalıştır, "ajan yazdı diyelim". Anlatım aynı.

## 7. ATÖLYE 2: kendi ürünün (14:50–15:12) **en önemli 22 dk**

**Slayt 33** (22:00 sayacı). **Herkes aynı yerde çalışır: `ogrenci_paketi` klasörü.**

| Öğrencinin durumu | Ne yapar |
|---|---|
| **Örnek proje seçti** (yorum, harcama, not, etkinlik) | Veri dosyası `veri/` içinde hazır. Tuvalde o dosyayı seçer, ajan okur. |
| **Kendi fikri var, veri gerekiyor** | Tuvalde "uygun dosya yok, ajan örnek veri üretsin" seçer. Ajan `örnek_veri.csv` üretir. |
| **Kendi fikri, veri gerekmiyor** | "Veri dosyası gerekmiyor" seçer. |
| **Hepsinde** | `analiz.py` ve `veri/` dosyalarına dokunulmaz, yeni dosyalar klasöre eklenir. |

Öğrenci kendi bilgisayarında:

| Dk | Öğrenci | Sen |
|---|---|---|
| 0–3 | Tuvalde **"Programım hangi veriyi okuyacak?"** alanını seç, **AI brief'ini kopyala**, ajanı **`ogrenci_paketi` klasöründe** aç, yapıştır | Ajan açılmayanları ikili yap |
| 3–6 | **Önce plan** yazdırsın, oku, onayla | Masaları gez: "Plan senin tuvaline uyuyor mu?" |
| 6–14 | **Görev 1**: yazdır, çalıştır, çıktıyı oku | "Bir seferde tek görev" hatırlat |
| 14–18 | Çalışıyorsa **commit**, sonra görev 2 | Git yoksa commit'i atla |
| 18–22 | Yanındakine göster ve anlat | 2–3 kişiyi sesli anlattır |

**Başlarken (ilk dakika):** Herkese söyle: "Klasörde `ls` (Windows: `dir`) yazın, `veri/` görünüyor mu? Görünmüyorsa yanlış klasördesiniz." Ajan veri dosyasını bulamazsa kendi dosyasını uydurur, sütunlar ve tarih biçimi gerçek dosyadan farklı olur.

**Her görevde (en önemli kural):** "Ajanın verdiği test komutunu **kendiniz çalıştırın**, çıktıyı okuyun. 'Devam' yazmadan önce bir kez bakın." Ajan "doğruladım" der, doğrulanmış sayılması için sen doğrulamalısın. Bu, dersin ana mesajı.

**Erken bitirenler için (MVP 22 dk dolmadan hazırsa):**
1. Tuvaldeki **3 kırıcı girdiyi** kendi ürününde dene. Kırma yarışına zaten hazırlanmış olursun.
2. Tuvalden **README.md indir**, klasöre koy.
3. `git init`, `git add .`, `git commit -m "mvp hazir"` (Git yoksa atla).
4. **6. görevi kendin yaz** ve ajana ver, "önce plan" diyerek. Ürününü bir adım ileri taşı.
5. Yanındakinin ürününü kırmaya çalış.

**Gerçek dosyayla kırma örneği (etkinlik ürünü):** Ajan tarihi `GG.AA.YYYY` varsaymışsa `veri/etkinlik.csv` (`2026-12-12` biçimi) ile denettir. Tüm tarihler "geçersiz" sayılıp atlanır. "Çalıştı ama yanlış söylüyor" örneği.

**Sık sorunlar:**
| Gördüğün | Söyleyeceğin |
|---|---|
| Ajan çok şey yazdı, çalışmıyor | "Görev 1'i daha küçük yaz. Sadece X'i yap." |
| Hata mesajı | "İlk satırı oku, ajana ver: ne yaptım, ne bekledim, ne oldu." |
| Ajan açılmıyor | "Yanındakiyle ikili. Biri yazdırır, diğeri doğrular." |
| Proje çok büyük | "MVP'yi tek akışa indir." |

## 8. Kırma yarışı: 15:12–15:22 (10 dk, kendi ürününü kırar)

| Slayt | Ne yaparsın |
|---|---|
| **35** | "Çalıştı. Peki doğru mu?" |
| **37** | Her öğrenci **tuvaldeki 3 kırıcı girdiyi** kendi ürününde dener. Hata bulunca **ajana verir, önce "neden oldu?" diye sorar, düzelttirir, aynı girdiyle tekrar dener.** |
| **38** | Çıkarım: çöken dürüsttür, yanlış söyleyen tehlikelidir, yavaş ölçekte patlar. |

**Ürünü çalışmayanlar için yedek:** `ogrenci_paketi.zip` içindeki `veri/` dosyalarını `analiz.py` ile denesinler (`bos.csv` çöker, `turkce.csv` yanlış söyler, `buyuk.csv` yavaş). Cevaplar: `OGRETMEN_CEVAP_ANAHTARI.md`.

## 9. Yayınla ve kapanış: 15:22–15:30

| Slayt | Ne yaparsın |
|---|---|
| **41** | Repo = vitrin. README, commit, demo, bilinen sınırlar. |
| **43** | 30 günlük yol haritası. Tuvalde hafta alanlarını doldur. **"README.md indir"** göster. |
| **45** | Bu akşam 3 adım. |
| **46** | Çıkış bileti: 3 soru + 4 kutu (tuval, 5 görev, **çalışan ürün**, 3 kırıcı girdi). |
| **47** | Kapanış, QR. |

---

## Zaman taşarsa

| Sorun | Çözüm |
|---|---|
| 5 dk geç | Slayt 38 ve 41'i tek cümleyle geç. |
| 10 dk geç | Demoyu 3 dk'ya indir. Atölye 2'yi **kısaltma**. |
| Ajan kurulumu sınıfı yavaşlatıyor | Atölye 1'i bitirirken kuramayanı ikiliye ver. |

## Hızlı özet

```
SUNUM (1–16) → TUVAL (atölye 1) → SUNUM (22–23) → TUVAL (backlog)
→ MOLA → SUNUM (28, 32) → TUVAL (brief kopyala) → TERMİNAL (demo)
→ SUNUM (33) → ÖĞRENCİLER KENDİ AJANLARIYLA (22 dk)
→ SUNUM (35, 37, 38) → ÖĞRENCİLER KIRAR → SUNUM (41, 43) → TUVAL → SUNUM (45–47)
```
