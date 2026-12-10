# Kurulum Rehberi: Windows · macOS · Linux

Yarınki oturum için üç şey lazım: **terminal**, **Python 3** ve **bir kod editörü**. İkisi çoğu bilgisayarda hazırdır. Kuramazsan sorun değil: yanındakiyle ikili çalışırız.

## 1. Terminali aç

| Sistem | Nasıl |
|---|---|
| Windows | Başlat menüsünde **Terminal** veya **PowerShell** yaz, aç |
| macOS | `Cmd + Boşluk`, **Terminal** yaz |
| Linux | `Ctrl + Alt + T` |

## 2. Python 3 var mı?

Terminale yaz:

```
python --version
```

macOS ve Linux'ta çoğunlukla:

```
python3 --version
```

`Python 3.x.x` görüyorsan hazırsın.

**Görmüyorsan:** [python.org/downloads](https://www.python.org/downloads/) adresinden indir. Windows'ta kurulumda **"Add python.exe to PATH"** kutusunu işaretle.

## 3. Bir kod editörü

Hangisi varsa onu kullan. **VS Code şart değil.** Örnekler: VS Code, Notepad++, Sublime Text, PyCharm, gedit, Kate, Vim. Not Defteri bile işe yarar.

## 4. (İsteğe bağlı) Git

```
git --version
```

Yoksa şimdilik geç.

## 5. AI ajanı: bunu sen kurmak zorunda değilsin

Eğitimde ürününü kendi AI ajanınla yapacaksın. **Elinde hangisi varsa onu kullan:**

| Araç | Kurulum | Başlat |
|---|---|---|
| Claude Code | Windows: `irm https://claude.ai/install.ps1 \| iex`  /  macOS, Linux: `curl -fsSL https://claude.ai/install.sh \| bash` | `claude` |
| Codex (OpenAI) | `npm install -g @openai/codex` (Node.js gerekir) | `codex` |
| Antigravity | Windows: `irm https://antigravity.google/cli/install.ps1 \| iex`  /  macOS, Linux: `curl -fsSL https://antigravity.google/cli/install.sh \| bash` | `agy` |
| Cursor | cursor.com/download, klasörü aç, Agent paneli (Ctrl/Cmd + I) | editörde |
| VS Code | GitHub Copilot eklentisi, Copilot Chat, **Agent** modu | editörde |

Terminal araçlarında kurulumdan sonra terminali kapatıp yeniden aç, proje klasörüne gir ve komutu yaz. Tarayıcıdan giriş yapman istenir.

> Not: Ücretsiz kota ve kurulum komutları sık değişiyor, hepsini denemedim. Güncel talimat için aracın kendi sayfasına bak. Çalışmazsa 5 dakikadan fazla uğraşma, eğitimde yanındakiyle ikili çalışırsın.

## 6. Dosyaları al

Hocan sana bir `ogrenci_paketi.zip` dosyası verecek. Zip'i bir klasöre çıkar. İçinde `analiz.py` ve `veri/` klasörü olacak.

Terminalde o klasöre git:

```
cd Masaüstü/ogrenci_paketi
```

Deneme:

```
python analiz.py veri/yorumlar.csv
```

Şunu görmelisin:

```
Toplam yorum: 100
Olumlu  : 62 (%62)
Olumsuz : 28 (%28)
Nötr    : 10 (%10)
```

Bunu gördüysen hazırsın.

## Takıldım

- 2 dakikadan fazla uğraşma. Yanındakiyle eşleş.
- `python` komutu bulunamadı → `python3` dene.
- Windows'ta "python" yazınca Microsoft Store açılıyorsa Python kurulu değil. python.org'dan kur.
