# Nutmeg 🐿️

**Mac'in menü çubuğunda ya da Windows'un sistem tepsisinde yaşayan minik bir sincap: belleği ve diski izler, bilgisayarın *neden* yavaşladığını söyler, güvenle temizler.**

[English](README.md) · [macOS](#macos-kurulum) · [Windows](#windows-kurulum)

<p align="center"><img src="Assets/demo.gif" width="520" alt="Nutmeg demo"></p>

## Neden

MacBook'um sık sık "Uygulama belleğiniz tükendi" deyip uygulamaları kapatıyordu. Etkinlik Monitörü sayıları gösteriyordu ama nedeni göstermiyordu:
disk %97 doluydu, bu yüzden **swap büyüyemiyordu**, RAM taşınca da macOS süreçleri öldürüyordu.
Windows'ta da aynı tuzak var: disk dolunca **sayfa dosyası** büyüyemez ve "Bilgisayarınızın belleği azaldı" uyarısı gelir.
RAM'i *ya da* diski gösteren araçlar bu bağı kurmuyor. Nutmeg **bellek, swap / sayfa dosyası ve diski birlikte** izler,
uygulamalar kapanmaya başlamadan *önce* durumu insan diliyle anlatır.

Durum: macOS **v0.4**, Windows **v0.2**. Arayüz Türkçe ve İngilizce.

## Ne yapar

- **Görünen bir ruh hâli**: menü çubuğunda / tepside rahat, terliyor, panik, süpürüyor, kış uykusu.
  İstersen **masaüstünde** sürüklenebilir bir sincap; durum kötüleşince konuşma balonuyla kendiliğinden konuşur.
- **Uygulama bazında bellek** (Chrome'un 20 yardımcı süreci tek satır), tek tıkla *nazikçe* kapatma.
- Sistemin **"bellek az" sinyalini** anında yakalar, yoklama gecikmesi yok.
- **Diski kim büyüttü?** Ev klasörünün günlük boyut fotoğrafı, bu hafta neyin büyüdüğünü gösterir.
- **Kim çökertti?** Sistemin düşük bellek kayıtlarını okur: uygulamalar ne zaman kapatıldı, en büyük kimdi.
- **Önizlemeli temizlik**: neyin silineceğini tek tek boyutuyla gösterir, sen seçersin; istersen Çöp'e / Geri Dönüşüm Kutusu'na taşır.
  Önbellekler seçili gelir; simülatör ya da eski `node_modules` gibi büyükler yalnız *öneri* olarak gelir.
- **CLI + MCP sunucusu**: Claude Code gibi bir yapay zekâ ajanı "bilgisayarım neden yavaş?" sorusunu yanıtlayıp senin onayınla temizleyebilir.
- Küçük ve yerli: macOS'ta Swift, Windows'ta .NET; Electron yok.

| | macOS | Windows |
|---|---|---|
| Nerede yaşar | Menü çubuğu | Sistem tepsisi |
| "Bellek bitti" sinyali | Bellek baskısı + swap | Commit + sayfa dosyası |
| Çökme geçmişi | JetsamEvent kayıtları | Olay Günlüğü, Resource-Exhaustion-Detector (olay 2004) |
| Masaüstü sincabı | ✓ | ✓ |
| Açık / koyu tema | macOS'u izler | Windows'u izler |
| Temizlik nereye | Silinir ya da Çöp | Varsayılan Geri Dönüşüm Kutusu |
| Haftalık özet · Claude Code skill | ✓ | – |
| Komut satırı | `nutmeg` | `nutmeg-cli.exe` |

## macOS kurulum

> **İlk açılış:** Nutmeg henüz Apple'dan noter onayı almadı, bu yüzden macOS *"Nutmeg'in kötü amaçlı yazılım içermediği doğrulanamadı"* der.
> Bu, Apple'ın ücretli programı dışındaki geliştiricilerin uygulamalarına verilen standart uyarı; bir tespit değil. Açmak için:
> 1. **Bitti**'ye bas (*Çöp Sepeti'ne Taşı*'ya değil).
> 2. **Sistem Ayarları → Gizlilik ve Güvenlik**, en aşağı → Nutmeg'in yanındaki **Yine de Aç**, parolanla onayla.
>
> Ya da Terminal'de: `xattr -dr com.apple.quarantine /Applications/Nutmeg.app`. (Homebrew ile kurunca da aynı uyarı çıkar.)

Homebrew:
```sh
brew tap muhammedokanalageyik/tap
brew trust muhammedokanalageyik/tap        # Homebrew üçüncü taraf tap'e bir kez güvenmeni ister
brew install --cask nutmeg
```
Ya da [Releases](https://github.com/muhammedokanalageyik/nutmeg-releases/releases/tag/v0.4.0) sayfasından `.dmg`'yi indir.
macOS 14 Sonoma ve sonrası; evrensel (Apple silicon + Intel).

## Windows kurulum

1. [Releases](https://github.com/muhammedokanalageyik/nutmeg-releases/releases/tag/windows-v0.2.0) sayfasından indir:
   Intel/AMD için `Nutmeg-windows-x64`, Snapdragon/ARM için `-arm64`
   (Ayarlar → Sistem → Hakkında → *Sistem türü*).
2. Zip'in içinde zaten `Nutmeg\` klasörü var; zip'i bir **üst klasöre** çıkar
   (ör. `C:\Users\<sen>\Apps` → `C:\Users\<sen>\Apps\Nutmeg\Nutmeg.exe`). .NET kurmana gerek yok.
3. `Nutmeg.exe`'yi aç. Henüz imzasız olduğu için SmartScreen uyarabilir: *Ek bilgi → Yine de çalıştır*.
   İlk açılışta Başlat menüsüne kısayol eklenir.
4. Tepsideki sincaba tıkla. **⚙ Ayarlar**'da masaüstü sincabı, *Windows açılınca başlat* ve dil seçimi var.

Ya da PowerShell'den:
```powershell
$arch = if ($env:PROCESSOR_ARCHITECTURE -eq 'ARM64') {'arm64'} else {'x64'}
Invoke-WebRequest "https://github.com/muhammedokanalageyik/nutmeg-releases/releases/download/windows-v0.2.0/Nutmeg-windows-$arch-0.2.0.zip" -OutFile "$env:TEMP\nutmeg.zip"
Expand-Archive "$env:TEMP\nutmeg.zip" "$env:LOCALAPPDATA\Programs" -Force
Start-Process "$env:LOCALAPPDATA\Programs\Nutmeg\Nutmeg.exe"
```
Windows 10/11. Sorun bulursan issue aç.

## Komut satırı

İki sistemde de komutlar aynı; yalnız program adı farklı (macOS'ta `nutmeg`, Windows'ta `nutmeg-cli.exe`).
```sh
nutmeg durum            # anlık durum + uyarılar
nutmeg buyume 7         # son 7 günde diski büyütenler
nutmeg cokmeler         # bellek çökmesi geçmişi
nutmeg ozet             # haftalık özet (macOS)
nutmeg temizle          # önizleme, hiçbir şey silmez
nutmeg temizle --onay [--dahil=kural-id,…]          # temizle
```
- macOS varsayılan olarak siler, Çöp'e taşımak için `--cop` ekle. Windows varsayılan olarak Geri Dönüşüm Kutusu'nu kullanır, kalıcı silmek için `--kalici` ekle.
- Çıktı sistem dilini izler; zorlamak için `NUTMEG_LANG=tr` ya da `en`.

## Claude Code'dan kullanma (MCP)

```sh
# macOS
claude mcp add nutmeg --scope user -- ~/Applications/Nutmeg.app/Contents/Resources/nutmeg mcp
```
```powershell
# Windows
claude mcp add nutmeg --scope user -- "$env:LOCALAPPDATA\Programs\Nutmeg\nutmeg-cli.exe" mcp
```
Araçlar: `durum`, `en_cok_ram`, `disk_buyumesi`, `cokme_gecmisi`, `temizlik_onizle`, `temizle(onay, dahil, …)`; macOS'ta ayrıca `haftalik_ozet`.
Temizlik yalnız `onay: true` ile, yani önizlemeyi görüp "evet" dedikten sonra yapılır.

## Windows'a özel

- `%LOCALAPPDATA%\Nutmeg\ayarlar.json` → `"Korunan": ["java", "node"]`: bu süreçler için uyarı ve kapat düğmesi gösterilmez.
- Konsol uygulamalarında (java, python, cmd…) kapat düğmesi hiç yok; kapatılırlarsa "kaydet?" sormadan kapanırlar.
- `Nutmeg.exe --panel` / `--temizlik`: paneli ya da temizlik penceresini doğrudan açar.
- `NUTMEG_TEMA=acik|koyu`: açık ya da koyu temayı zorlar.
- Log: `%LOCALAPPDATA%\Nutmeg\nutmeg.log`.

## Lisans

İndirmesi ve kullanması ücretsiz. Nutmeg v0.5 ile kapalı kaynak oldu; Pro sürüm yolda.
Hata ve öneriler: [Issues](https://github.com/muhammedokanalageyik/nutmeg-releases/issues).
