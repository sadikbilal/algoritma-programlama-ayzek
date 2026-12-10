# Eğitmen Rehberi: Fikirden Ürüne (90 dk)

> **Güncel akış ve slayt numaraları için `SAHNE_AKISI.md`'ye bak.** Aşağıdaki dakika tablosu eski sürüm, yalnız hedefler ve atölye ipuçları geçerli.

## Büyük fikir

Birinci sınıflar kod yazmayı değil, **ne üreteceklerini, nasıl üreteceklerini ve kendilerini nasıl yönlendireceklerini** bilmiyor. Bu oturum onlara bir **ürün yolculuğu haritası** ve her aşama için **tek bir araç** veriyor:

| Aşama | Araç | Çıktı |
|---|---|---|
| 01 Problem | Problem cümlesi (4 boşluk) | Ölçülebilir bir problem |
| 02 Tanım | MVP + kapsam kararı + kabul ölçütü | Tek cümlelik ilk sürüm |
| 03 Plan | Backlog (1 görev = 1 commit) | 5 görev |
| 04 Üret | Tuval = AI brief'i, iste-oku-çalıştır-commit döngüsü | Çalışan prototip |
| 05 Doğrula | Kırma yarışı, 3 tür hata | Kırıcı girdi listesi |
| 06 Yayınla | README + commit geçmişi + bilinen sınırlar | Vitrin |
| 07 Öğren | 30 günlük yol haritası, "takıldım" merdiveni | Haftalık hedefler |

## Öğrenme hedefleri (oturum sonunda öğrenci...)

1. Kendi projesi için **ölçülebilir bir problem cümlesi** yazabilir.
2. **MVP'yi tek cümleyle** tanımlar ve 3 şeyi bilerek dışarıda bırakır.
3. İşi **5 küçük, test edilebilir göreve** böler.
4. AI ajanına **girdi + çıktı + kısıt + kabul ölçütü** ile brief verir ve çıktıyı doğrular.
5. Bir programı bozan **en az 2 girdi** bulur ve hata türünü ayırt eder (çöker / yanlış söyler / yavaş).
6. Önümüzdeki **30 gün için** haftalık bir plana sahiptir.

## Ölçme: oturum sonunda kontrol

- Çıkış bileti (slayt 45): 3 soruyu yanındakine anlatır.
- "Elinde var mı?" listesi: **ürün tuvali, 5 görevlik backlog, 3 kırıcı girdi, ilk görev**. 4/4 olan hedefe ulaşmıştır.
- Tuval sayfasındaki ilerleme çubuğu 24/24 ise tuval eksiksiz doldurulmuştur.
- Eksik kalan için ödev: bu akşam tuvalini bitirmek ve ilk commit'i atmak.

## Dakika dakika

| Dk | Bölüm | Slayt | Ne yaparsın | Öğrenci ne yapar |
|---|---|---|---|---|
| 0–11 | Açılış + sözlük + harita | 1–8 | QR slaydı girişte açık. Hook, BUG listesi, çıktılar, **6 kelime sözlüğü (6)**, 7 aşama haritası, rota | El kaldırır (BUG-01..05), QR'dan Python'u kontrol eder |
| 11–25 | Problem + tanım | 9–18 | Problem cümlesi, oylama, **cümleyi adım adım iyileştirme (13)**, MVP, kapsam, **MVP'yi nasıl keserim (17)**, kullanıcı hikâyesi | Oy verir, "neden?" cevaplar |
| 25–38 | **Atölye 1: tuval** | 19 | Masaları gez. "Ölçülebilir bir şey var mı? MVP tek cümle mi?" | İkili çalışır, `urun-tuvali.html` doldurur |
| 38–46 | Plan | 20–23 | Kanban, iyi görev, **büyük görevi 5'e bölme (23)**. 2 dk backlog yazdır. | 5 görev yazar |
| 46–51 | Mola | 24 | Demo klasörünü ve ajanı hazırla | Tuvali bitirmeyen tamamlar |
| 51–66 | Üret | 25–32 | **Sohbet mi ajan mı (26)**, roller, iyi istek, **brief'in 5 parçası (29)**, döngü, **commit (31)**, **8 dk canlı demo (32)** | İzler ya da kendi klasöründe dener |
| 66–78 | Doğrula | 33–38 | Çalıştı doğru mu, **doğrulamanın 3 sorusu (35)**, **6 dk kırma yarışı (36)**, 3 tür hata, ölçek/maliyet | Dosyaları kırar, tahtaya yazar |
| 78–84 | Yayınla + öğren | 39–43 | Repo anatomisi, 30 günlük yol haritası, takıldım merdiveni | Tuvaldeki hafta alanlarını doldurur |
| 84–90 | Kapanış | 44–46 | **Bu akşam 3 adım (44)**, çıkış bileti (45), kapanış (46) | Yanındakine anlatır |

Zaman sıkışırsa atla: slayt 38 (ölçek/maliyet) ve 43 (takıldım). Bunlar yayınlanan PDF'ten sonra okunabilir.

## Atölye 1 yönetimi (en kritik 13 dk)

- Tuval linki: `https://sadikbilal.github.io/algoritma-programlama-ayzek/urun-tuvali.html`
- Kâğıdı olanlar kâğıda yazabilir, sayfayı sonra doldurur.
- **Sık görülen hatalar ve ne dersin:**

| Gördüğün | Söyleyeceğin |
|---|---|
| "Herkes için bir uygulama" | "Kim? Adını söyleyebileceğin bir kişi var mı?" |
| Problemde sayı yok | "Bu sorun kaç dakika / kaç kez / kaç kişi?" |
| MVP üç özellik içeriyor | "Birini seç. Diğer ikisi 'sonra' listesine." |
| Kabul ölçütü "çalışsın" | "Çalıştığını nasıl anlarsın? Bir sayı ya da bir durum yaz." |
| "Fikrim yok" | Slayt 10'a dön: seni sinirlendiren bir şey söyle. |

- Her ikiliden birini seç, 20 saniye sesli okut. Tahtaya 2-3 cümle yaz.

## Canlı demo (8 dk)

Hazırlık: `yorum-analizi/` boş klasör, ajan açık, tuvalden "AI brief'ini kopyala" ile hazır brief.

1. Boş klasörde ajanı aç (30 sn).
2. Brief'i yapıştır, **önce plan iste**, planı sesli oku, onayla (1,5 dk). "Onayı körü körüne verme" vurgusu.
3. İlk görevi yazdır, çalıştır, çıktıyı oku (3 dk).
4. `git commit -m "csv dosyasini oku"` (1 dk).
5. Çıktıyı göster: 62 / 28 / 10. "Çalıştı. Peki doğru mu?" (slayt 34) (1 dk).

**Ajan çalışmazsa:** `hazirlik/analiz.py`'yi "ajanın yazdığı kod" olarak göster. Anlatım aynı kalır, çünkü ders ajanda değil, brief'te ve doğrulamada.

## Kırma yarışı (6 dk)

- Önce kâğıda: 3 sınır durumu (2 dk, slayt 36 kuralı).
- `ogrenci_paketi.zip` içindeki dosyalar. Cevaplar: `OGRETMEN_CEVAP_ANAHTARI.md`.
- Çıkarım (slayt 37): çöken program dürüsttür, **yanlış söyleyen program tehlikelidir**. `turkce.csv` bunun örneği.

## Öğrencilere sorabileceğin sorular (tartışma)

- "BUG-01..05'ten hangisi sendeydi?" (slayt 4)
- "B neden iyi problem tanımı?" (slayt 11)
- "Senin projende 'sonra' listesinde ne var?" (slayt 16)
- "AI ajanına neden önce plan yazdırıyoruz?" (slayt 28)
- "Çöken mi, yanlış söyleyen mi daha tehlikeli?" (slayt 37)

## Oturumdan önce kontrol listesi

- [ ] Antigravity (`agy`) kendi bilgisayarında kurulu ve girişli
- [ ] `hazirlik/analiz.py` çalışıyor (62 / 28 / 10)
- [ ] `yorum-analizi/` boş
- [ ] QR sayfası telefonda açılıyor
- [ ] Tuval sayfasında "Örnek doldur" ile brief üretiliyor
- [ ] Projeksiyonda terminal yazı tipi büyük (en az 18 pt)
- [ ] Telefon hotspot'u hazır
- [ ] `ogrenci_paketi.zip` yedek olarak flash bellekte

## Sunum dosyası

`Fikirden_Ureune_Algoritma_ve_Programlama.pptx`: her slaytta konuşmacı notu var (süre ve ne diyeceğin). PowerPoint'te sunucu görünümünü aç. PDF'te notlar yoktur.
