# Sahne akışı: tane tane, nereden nereye (14:00)

Bu dosya `YARIN_KISA_REHBER.md`'nin ayrıntılı hâli. Ne söyleyeceksin, neye basacaksın, nereye geçeceksin.

## 0. Hazırlık (13:15–13:50)

**Üç pencere aç, bu sırayla (Alt+Tab ile gezeceksin):**

| # | Pencere | Hazır hâli |
|---|---|---|
| 1 | **Sunum** (PowerPoint) | `Fikirden_Ureune_Algoritma_ve_Programlama.pptx` açık. Slayt 1'de. **Slayt gösterisini şimdi başlatma**, yansıtmadan hemen önce F5. |
| 2 | **Tarayıcı** | `https://sadikbilal.github.io/algoritma-programlama-ayzek/urun-tuvali.html` açık. Önce **Örnek doldur** de, sayfanın çalıştığını gör, sonra **Hepsini temizle**. |
| 3 | **Terminal** | `cd` ile `...\algoritma-programlama-sunum-ayzek\yorum-analizi` içinde. Yazı tipini büyüt (Ctrl + artı). |

**Dört kontrol:**
1. Terminalde `agy` yazınca ajan açılıyor mu? (Açılmıyorsa Bölüm 6'daki yedek plan.)
2. `cd ..` ile proje köküne çık, `python hazirlik/analiz.py veri/yorumlar.csv` çalıştır: **62 / 28 / 10** görmelisin. Sonra tekrar `cd yorum-analizi`.
3. Yansıtmayı dene: ekran çoğaltma, çözünürlük, ses gerekmiyor.
4. Telefonda QR sayfasını aç. Sınıfa girenler tarasın diye slayt 2 ekranda dursun.

**Slayt numarası notu:** 20 slayt gizli. Sunum sırasında alttaki numara **1, 2, 3, 4, 7, 8, 9...** diye atlar. Bu normal.

---

## 1. Açılış: 14:00–14:11

| Ne | Nasıl |
|---|---|
| **Slayt 1 → 2** | Giriş sırasında slayt 2 (QR) ekranda. "QR'ı tarayanlar Python'u kontrol etsin." |
| **Slayt 3** | "Kod yazmak ürün üretmek değildir." Dur. "AI kodu saniyeler içinde yazıyor. Peki ürünü kim çıkarıyor?" Cevap: sen. |
| **Slayt 4** | BUG-01..05'i oku, her birinde el kaldırt. "Bugün her birine bir araç vereceğim." |
| **Slayt 7** | 7 aşamalı harita. "Başı ve sonu sende, ortasını AI hızlandırır." |
| **Slayt 8** | Rota. "Yarısından fazlasında siz yapıyorsunuz." Sonunda söyle: "Bitirdiğinizde elinizde tuval, 5 görev, 3 kırıcı girdi ve ilk görev olacak." |

---

## 2. Problem ve MVP: 14:11–14:25

| Ne | Nasıl |
|---|---|
| **Slayt 9** | Bölüm 01. "Ürün, bir problemin çözümüdür." |
| **Slayt 11** | A / B / C oylaması. Elle oyla. Sor: "B'yi iyi yapan ne?" (kim + durum + sayı). |
| **Slayt 12** | 4 boşluk: KİM, DURUM, PROBLEM, SONUÇ. B cümlesini parçala. |
| **Slayt 13** | Kötü, daha iyi, iyi. "Test: 10 saniyede anlaşılıyor mu?" |
| **Slayt 15** | MVP: kaykay, araba değil. "Az ama çalışan." |
| **Slayt 16** | İçerde / sonra. "Senin projende hangisi sonra?" |

---

## 3. ATÖLYE 1: 14:25–14:38 (en önemli kısım)

**Geçiş:**
1. **Slayt 19**'u göster (13:00 sayacı, 5 adım).
2. Öğrencilere söyle: "QR sayfasından ya da bu adresten tuvali açın." Adres slaytta yok, bu yüzden **Alt+Tab ile tarayıcıya (pencere 2) geç**. Ekranda tuval açık dursun. Adresi tahtaya yaz ya da söyle: `sadikbilal.github.io/algoritma-programlama-ayzek`, sayfadan "Ürün tuvalini aç".
3. İkili çalışsınlar: biri yazar, diğeri "neden?" diye sorar.

**Masaları gezerken sor:**
- "Problem cümlende sayı var mı?"
- "MVP tek cümle mi? İçinde 've' kaç tane?"
- "Kimin derdi? Adını söyleyebilir misin?"

**13. dakikada:** 2–3 ikiliyi cümlelerini sesli okutarak bitir. **Sunuma dön: Alt+Tab → pencere 1.**

---

## 4. Plan: 14:38–14:46

| Ne | Nasıl |
|---|---|
| **Slayt 22** | Solda kötü görevler, sağda iyi olanlar. Her kötü görev için sor: "Bunu bitirdiğimi nasıl anlarım?" |
| **Slayt 23** | "Yorum analizcisi yap" → 5 küçük görev, her birinde test. "Testini yazamıyorsan görev büyüktür." |
| **Atölye (2 dk)** | **Alt+Tab → tuval.** Herkes backlog bölümüne 5 görev yazsın. **Sonra sunuma dön.** |

## 5. Mola: 14:46–14:51

**Slayt 24** (5:00). Bu sırada:
1. **Terminalde (pencere 3):** `agy` ile ajanı aç, çalıştığını gör.
2. **Tuvalde (pencere 2):** **Örnek doldur** de, sayfa hazır dursun. (Demoda brief'i buradan kopyalayacaksın.)

---

## 6. Üret: 14:51–15:06

| Ne | Nasıl |
|---|---|
| **Slayt 28** | "İyi istek = tuvalin = brief'in." Görev, Girdi, Çıktı, Kısıt, Bitti. Üç kural: tek görev, önce plan, kabul ölçütü ver. |
| **Slayt 32** | **Canlı demo.** Ekranda 6 adımlık liste var. Sunumu bırak, adımlar: |

**Demo adımları (8 dk):**
1. **Alt+Tab → tuval.** **"AI brief'ini kopyala"** düğmesine bas ("Brief kopyalandı" görünür).
2. **Alt+Tab → terminal.** `agy` açıksa: brief'i yapıştır (Ctrl+V), yazının sonuna ekle: **"Önce plan yaz, ben onaylamadan kod yazma."**
3. Ajan planı yazınca **sesli oku**: "Mantıklı mı? Kapsam dışına çıkıyor mu?" Onayla.
4. İlk görevi yazdırsın, çalıştır, çıktıyı oku.
5. `git init`, `git add .`, `git commit -m "csv oku"` (Git yoksa söyleyerek geç).
6. **Alt+Tab → sunum.**

**Ajan açılmıyorsa (yedek plan):** Terminalde `cd ..`, sonra `python hazirlik/analiz.py veri/yorumlar.csv` çalıştır. "Bunu ajan yazdı diyelim." Anlatım aynı kalır. Çünkü ders ajanda değil, brief'te ve doğrulamada.

---

## 7. Doğrula: 15:06–15:18

| Ne | Nasıl |
|---|---|
| **Slayt 34** | "Çalıştı. Peki doğru mu?" 62/28/10 var. Sor: "Bu sonuca güvenir misiniz?" |
| **Slayt 36** | Kırma yarışı. **Önce kâğıda** 3 kırıcı girdi yazsınlar (2 dk). Sonra paketten dosyaları denesinler (4 dk). |
| **Terminal** | Proje kökünde (`cd ..`). Sen de göster: |

```
python hazirlik/analiz.py veri/bos.csv        # ZeroDivisionError (çöker)
python hazirlik/analiz.py veri/turkce.csv     # 1 olumlu / yanlış (yalan söyler)
python hazirlik/analiz.py veri/buyuk.csv      # ~30 sn (yavaş)
python hazirlik/analiz_duzeltilmis.py veri/buyuk.csv   # ~1 sn
```
Windows'ta Türkçe bozulursa başına `python -X utf8` ekle.

| Ne | Nasıl |
|---|---|
| **Slayt 37** | "Çöken program dürüsttür. Yanlış söyleyen program güveni çalar." `turkce.csv` 7 yerine 1 dedi, hata vermedi. |

---

## 8. Yayınla + kapanış: 15:18–15:30

| Ne | Nasıl |
|---|---|
| **Slayt 40** | Repo = vitrin. README, commit geçmişi, demo, bilinen sınırlar. |
| **Slayt 42** | 30 günlük yol haritası. "Her hafta sonu 1 commit, 1 ekran görüntüsü." |
| **Alt+Tab → tuval** | Hafta 1–4 alanlarını doldursunlar (1–2 dk). Ardından **"README.md indir"** gösterip sunuma dön. |
| **Slayt 44** | Bu akşam: 3 adım, 30 dk. |
| **Slayt 45** | Çıkış bileti: 3 soruyu yanındakine anlat, sonra 4 kutu say (tuval, 5 görev, 3 kırıcı girdi, ilk görev). |
| **Slayt 46** | Kapanış, QR. "Şimdi sıra sende." |

---

## Zaman taşarsa

| Sorun | Çözüm |
|---|---|
| 5 dk geç | Slayt 37 ve 40'ı tek cümleyle geç. |
| 10 dk geç | Slayt 42'yi de atla, "hafta planını tuvalde bu akşam doldurun" de. |
| Atölye uzuyor | **Kısaltma.** Demo'yu 5 dakikaya çek. |

## Hiçbir şey çalışmazsa
Tuval ve sunum yeter. Öğrenciler tuvali tarayıcıda doldurur, sen kırma yarışını terminalden yaparsın. Ajan olmadan da ders aynı.

## Hızlı özet: nereden nereye

```
SUNUM (1-16)  →  Alt+Tab TUVAL (atölye 13 dk)  →  SUNUM (22-23)
   →  TUVAL (backlog 2 dk)  →  SUNUM (24 mola)
   →  SUNUM (28, 32)  →  TUVAL (brief kopyala)  →  TERMİNAL (ajan, demo)
   →  SUNUM (34, 36, 37)  →  TERMİNAL (kırma)  →  SUNUM (40, 42)
   →  TUVAL (hafta planı)  →  SUNUM (44, 45, 46)
```
