# Bugün 14:00: kısa rehber (1 sayfa)

> Adım adım, "şu slayttan şuraya geç" anlatımı için: `SAHNE_AKISI.md`.

## Fikir
Sunum sadece iskelet. İşin kendisi iki yerde yapılıyor: **ürün tuvali** (öğrenciler) ve **terminaldeki demo** (sen). Sunumu açıp tuvale geçiyorsun, sonra geri dönüyorsun.

## Bu akşam (20 dk)
1. QR sayfasını telefonundan aç, tuvalde **Örnek doldur**'a bas. Çalışıyor mu bak.
2. `hazirlik/analiz.py veri/yorumlar.csv` çalıştır. **62 / 28 / 10** çıkmalı.
3. Antigravity (`agy`) kurulu mu, `yorum-analizi/` içinde açılıyor mu dene. Olmazsa yedek plan: demoda `hazirlik/analiz.py`'yi "ajanın yazdığı kod" diye göster. Ders yine aynı.
4. Sunumu PowerPoint'te aç. **Sunucu görünümü** (notlar) ve yansıtmayı dene.
5. Pil, şarj, HDMI/adaptör, telefon hotspot.

## Ekran düzeni (3 pencere, Alt+Tab)
| Pencere | Ne açık |
|---|---|
| 1 | Sunum (PowerPoint, tam ekran) |
| 2 | Tarayıcı: tuval sayfası `.../urun-tuvali.html` (önce **Örnek doldur** ile hazırla, sonra **Hepsini temizle**) |
| 3 | Terminal: `yorum-analizi/` klasöründe, yazı tipi büyük (Ctrl + artı) |

## Slaytlar zaten sadeleştirildi
Sunum dosyasında **26 slayt görünür, 20 slayt gizli**. Gizliler silinmedi, sunum sırasında atlanır. Zamanın olursa gizli bir slaydı açarsın (sol listede soluk görünür). Hepsi: `Fikirden_Ureune_TUM_slaytlar.pdf`.

## Akış (yalnız yapacakların)
| Saat | Ne yap | Slayt |
|---|---|---|
| 14:00 | Açılış, BUG listesi (el kaldırt), 7 aşama haritası, rota | 1–8 |
| 14:11 | **Problem**: "hangisi iyi" oylaması, 4 boşluklu cümle | 9–13 |
| 14:20 | **MVP + kapsam**: tek cümle, "sonra" listesi, kabul ölçütü | 15, 16 |
| 14:25 | **ATÖLYE 1 (13 dk)**: tuvali aç. Adım 1–5 slaytta yazıyor. Masaları gez. | 19 |
| 14:40 | **Plan**: iyi görev + 5 göreve bölme. 2 dk backlog yazdırt. | 22, 23 |
| 14:48 | **Mola 5 dk**: terminali hazırla | 24 |
| 14:53 | **Demo (8 dk)**: tuvalden "AI brief'ini kopyala" → ajana yapıştır → önce plan → ilk görev → çalıştır → commit | 28, 32 |
| 15:08 | **Kırma yarışı (6 dk)**: önce kâğıda tahmin, `bos.csv`, `turkce.csv`, `buyuk.csv` | 34, 36, 37 |
| 15:20 | **Repo + 30 gün planı**: README, haftalık hedef | 40, 42 |
| 15:26 | **Kapanış**: bu akşam 3 adım, çıkış bileti, QR | 44–46 |
| 15:30 | Bitti |

Bu akışta ~8 dakika tampon var. Taşarsan atla: slayt 37 ve 40.

## Demo adımları (elinin altında dursun)
```
cd yorum-analizi
agy                    # ajan açılır
```
Ajana tuvalden kopyaladığın brief'i yapıştır. İlk cümlen: **"Önce plan yaz, ben onaylamadan kod yazma."** Planı sesli oku, onayla, 1. görevi yazdır.

```
python analiz.py ../veri/yorumlar.csv
git init ; git add . ; git commit -m "csv oku"
```
(Git yoksa commit'i sözle anlat, kurdurma.)

## Kırma yarışı (kısa)
Öğrenci paketini indirmiş olmalı. Söyle: **"Önce kâğıda 3 girdi yaz, sonra dene."** Çıkarım: çöken program dürüsttür, yanlış söyleyen tehlikelidir (`turkce.csv`: 7 yerine 1 olumlu). Cevaplar: `OGRETMEN_CEVAP_ANAHTARI.md`.

## Ters giderse
| Durum | Ne yaparsın |
|---|---|
| Ajan açılmıyor | `analiz.py`'yi "ajanın yazdığı kod" göster. Anlatım aynı. |
| Öğrenci Python kuramadı | Yanındakiyle çalışsın. Tuvali tarayıcıdan yapar. |
| Wi-Fi yok | Telefon hotspot. Tuval sayfası bir kez yüklendiyse internetsiz de çalışır, o yüzden sunumdan önce aç. |
| Tuval açılmıyor | Kâğıda yazdır, sonra eve gidince doldurur. |
| Zaman taşıyor | Slayt 37, 40, 42'yi atla. Atölyeyi kısaltma. |

## Tek cümlelik hedef
Çıkışta herkes **tuvalini**, **5 görevini**, **3 kırıcı girdisini** ve **ilk görevini** göstermeli.
