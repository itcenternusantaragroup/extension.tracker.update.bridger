# Extension Tracker Update Bridger

Repository ini adalah **bridger** (jembatan distribusi) untuk extension Chrome Tracker. File extension dirilis di sini, lalu di-unpack dan dipasang di Chrome melalui **Load unpacked**.

> Repository ini hanya untuk distribusi rilis.

## Isi Repository

| File | Keterangan |
| --- | --- |
| `update.xml` | Manifest update dengan format Chrome (`gupdate`, protocol 2.0): ID extension, versi, dan URL unduhan. |
| `README.md` | Dokumentasi ini. |

## Instalasi

1. Buka halaman [Releases](https://github.com/itcenternusantaragroup/extension.tracker.update.bridger/releases) dan unduh file rilis terbaru.
2. Unpack (ekstrak) file ke folder yang permanen, misalnya `C:\ChromeExtensions\tracker`.
3. Buka `chrome://extensions` di Chrome.
4. Aktifkan **Developer mode** di kanan atas.
5. Klik **Load unpacked**.
6. Pilih folder hasil ekstrak, yaitu folder yang langsung berisi `manifest.json`.

Jangan hapus atau pindahkan folder tersebut setelah dipasang. Chrome membaca file extension langsung dari folder itu.

## Update Extension

Extension yang dipasang lewat **Load unpacked** tidak diperbarui otomatis oleh Chrome. Untuk memperbarui:

1. Unduh rilis terbaru.
2. Ganti isi folder extension yang lama dengan isi rilis baru. Gunakan lokasi folder yang sama.
3. Buka `chrome://extensions`, lalu klik tombol **Reload** pada extension.
4. Pastikan nomor versi yang tampil sudah sesuai dengan rilis.

## Membuat Rilis Baru

1. Naikkan `version` di `manifest.json` pada source extension.
2. Kemas file extension, dengan `manifest.json` berada di root paket.
3. Buat rilis baru di GitHub Releases dan lampirkan paket tersebut.
4. Perbarui `version` dan `codebase` di `update.xml`.
5. Commit dan push perubahan.

## Format `update.xml`

```xml
<?xml version='1.0' encoding='UTF-8'?>
<gupdate xmlns='http://www.google.com/update2/response' protocol='2.0'>
  <app appid='chnjflodbobmmbeplbgpgkojieeaeeif'>
    <updatecheck codebase='URL_FILE_RILIS' version='VERSI' />
  </app>
</gupdate>
```

| Atribut | Keterangan |
| --- | --- |
| `appid` | ID extension (`chnjflodbobmmbeplbgpgkojieeaeeif`). |
| `codebase` | URL langsung ke file rilis. |
| `version` | Versi rilis. Harus sama dengan `version` di `manifest.json`. |

**Catatan:** mekanisme update otomatis bawaan Chrome membaca `update.xml` hanya untuk extension berbentuk `.crx` yang dipasang dengan `update_url`, bukan untuk **Load unpacked**. Di Windows, pemasangan `.crx` dari luar Chrome Web Store umumnya memerlukan enterprise policy.
