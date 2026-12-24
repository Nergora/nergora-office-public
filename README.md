# Nergora Ofis Kit — Genel Sürüm Deposu

Bu depo, **Nergora Ofis Kit** masaüstü uygulamasının **herkese açık sürüm paketlerini** ve
**güncelleme bildirimini** (`update-manifest.json`) barındırır.

Uygulama ücretsizdir; lisans anahtarı gerektirmez. Tüm araçlar bilgisayarınızda çalışır.

## Sürüm paketleri

Yayınlanan kurulum dosyaları [Releases](../../releases) bölümündedir:

| Platform | Paketler |
| --- | --- |
| macOS (Apple Silicon) | `…-osx-arm64.pkg` (kurulum), `…-osx-arm64.zip` (taşınabilir) |
| Windows x64 | `…-win-x64-Setup.exe` (kurulum), `…-win-x64.zip` (taşınabilir) |
| Linux x64 | `…-linux-x64.deb` (Debian/Ubuntu), `…-linux-x64.tar.gz` (taşınabilir) |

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
