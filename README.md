# Nergora Ofis Kit — Genel Sürüm Deposu

Bu depo, **Nergora Ofis Kit** masaüstü uygulamasının **herkese açık sürüm paketlerini** ve
**güncelleme bildirimini** (`update-manifest.json`) barındırır.

Uygulama ücretsizdir; lisans anahtarı gerektirmez. Tüm araçlar bilgisayarınızda çalışır.

## Windows: Microsoft Store ✅

**Nergora Ofis Kit artık Microsoft Store'da yayında:**
[apps.microsoft.com/detail/9N6GDG56VNS8](https://apps.microsoft.com/detail/9N6GDG56VNS8)

Mağazadan kurulum **tek tıktır**, SmartScreen uyarısı çıkmaz ve uygulama kendini otomatik
günceller. Doğrudan Mağaza uygulamasında açmak için:
`ms-windows-store://pdp/?productid=9N6GDG56VNS8`

### winget ile kurulum (Windows)

Uygulama Microsoft Store'da olduğu için **winget** ile de kurulabilir (ayrıca gönderim
gerekmez; winget uygulamayı `msstore` kaynağından görür):

```powershell
winget install --id 9N6GDG56VNS8 --source msstore
```

## Sürüm paketleri

Yayınlanan kurulum dosyaları [Releases](../../releases) bölümündedir:

| Platform | Paketler |
| --- | --- |
| macOS (Apple Silicon) | `…-osx-arm64.pkg` (kurulum), `…-osx-arm64.app.zip` (taşınabilir) |
| Windows x64 | `…-win-x64-Setup.exe` (kurulum), `…-win-x64.zip` (taşınabilir), `…-win-x64.msixupload` (Microsoft Store) |
| Linux x64 | `…-linux-x64.deb` (Debian/Ubuntu), `…-linux-x64.tar.gz` (taşınabilir) |

## Microsoft Store (Windows)

Windows sürümü **Microsoft Store** üzerinden de yayınlanır. Mağaza paketleri Microsoft
tarafından otomatik imzalandığı için kullanıcılar SmartScreen uyarısı görmeden kurar;
geliştirici kod imzalama sertifikası gerekmez. Mağazaya yüklenen paket
`…-win-x64.msixupload` dosyasıdır ve dağıtımda Microsoft kendi sertifikasıyla imzalar.

## Güncelleme akışı

Uygulama, Hakkında ekranında ve açılışta bu depodaki `update-manifest.json` dosyasını okur;
yeni sürüm varsa kullanıcıya bildirir ve platformuna uygun paketi indirmesini sağlar.
Manifest geçmişi `surumler/` altında sürüm bazında saklanır.

## Dosya bütünlüğü

Manifestteki `sha256` değeriyle indirdiğiniz dosyayı doğrulayabilirsiniz:

```bash
shasum -a 256 Nergora-Ofis-Kit-*.pkg     # macOS / Linux
certutil -hashfile Nergora-Ofis-Kit-*.exe SHA256   # Windows
```

---

## İlk açılış (kod imzasız sürüm)

Nergora Ofis Kit ücretsizdir ve **ücretli kod imzalama sertifikası kullanılmaz**. Bu nedenle
işletim sistemleri ilk açılışta uyarı gösterebilir; aşağıdaki adımlar bir kez yapılır:

### macOS (Apple Silicon)
1. `…-osx-arm64.app.zip` dosyasını indirip açın.
2. `Nergora Ofis Kit.app` uygulamasını **Applications** klasörüne sürükleyin.
3. Uygulamaya **sağ tık → Aç** yapın ve onaylayın (sonraki açılışlar normal çalışır).

   Alternatif (Terminal, tek satır):
   ```bash
   xattr -dr com.apple.quarantine "/Applications/Nergora Ofis Kit.app"
   ```
   `…-osx-arm64.pkg` indirdiyseniz: dosyaya **sağ tık → Aç**.

### Windows x64
1. `…-win-x64-Setup.exe` dosyasını çalıştırın (yönetici izni istemez).
2. **"Windows korumalı bölüm" / SmartScreen** uyarısı çıkarsa:
   **Ek bilgi → Yine de çalıştır** deyin.

### Linux x64
- Debian/Ubuntu: `sudo apt install ./Nergora-Ofis-Kit-*.deb` → menüde "Nergora Ofis Kit"
- Taşınabilir: `.tar.gz` açın, `Nergora.OfisKit.Desktop` dosyasını çalıştırın

> Sertifikalar ileride sağlanırsa sürümler otomatik imzalanır ve bu adımlar gerekmez.

> Store dışı kurulum için `…-win-x64-Setup.exe` kullanılır. Bu dosya ücretli bir kod imzalama
> sertifikasıyla imzalanmadığından Windows ilk açılışta SmartScreen uyarısı gösterebilir
> ("Ek bilgi → Yine de çalıştır"). `…-win-x64.msixupload` yalnızca mağaza gönderimi içindir;
> elle kurulum için tasarlanmamıştır.
