## Baixar o instalador (Windows)

<p align="center"><a href="https://github.com/GustavoRSNery/rustyfiles/releases/download/central-v1.0.0/Setup.exe"><img src="docs/baixar-windows.svg" alt="Baixar para Windows (Setup.exe)" width="340"></a></p>

<p align="center">Instala o rustyfiles, o HyperDownload e o inalterm nas versões revisadas, com conferência sha256 e preparo da extensão do Chrome.</p>

sha256: `dafbdddc0e19e479886f279b9f864304f39883eaef068a4563bacee00e808103`
O arquivo não tem assinatura digital; se o Windows mostrar o aviso do SmartScreen, use Mais informações > Executar assim mesmo.

---

<p align="center"><img src="assets/hyperdownload-256.png" width="112" alt="HyperDownload"></p>

<h1 align="center">HyperDownload</h1>

<p align="center">
  <b>The download manager of <a href="https://github.com/gelenmedya/rustyfiles">rustyfiles</a>.</b><br>
  Many connections per file, pause and resume, torrents and magnet links, and videos you can watch before they finish.<br>
  Written in Rust, free and open source.
</p>

<p align="center">
  <a href="https://github.com/gelenmedya/hyperdownload/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/gelenmedya/hyperdownload?label=release&color=ff6a1a&labelColor=232326"></a>
  <img alt="Windows 11, x64 and ARM64" src="https://img.shields.io/badge/Windows_11-x64_|_ARM64-3d3d44?labelColor=232326">
  <a href="LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-3d3d44?labelColor=232326"></a>
</p>

## Install

HyperDownload is an add-on: it comes through rustyfiles and needs it.

1. In rustyfiles open **Settings › Add-ons › HyperDownload** and click **Install**. It is downloaded from this repository's
   releases, checked against its SHA-256 before it is installed, and can be removed from the same page at any time.
2. That is all for downloads started in rustyfiles. For the browser's downloads, add the extension (below).

## Use it

- **Right-click a folder's empty space › Download from a link…** (also in the command palette): type or paste an http, https or
  magnet link and the file downloads into that folder. A link you copied is filled in for you.
- **Paste a link into a folder:** rustyfiles offers to download it there.
- **A .torrent file:** right-click › **Download with HyperDownload**. A torrent with several files asks which ones you want.
- **From Windows:** `hyperdownload.exe file.torrent` and `hyperdownload.exe "magnet:?..."` hand the torrent or link to the running
  program (started first when it is not running) and show it in rustyfiles. `hyperdownload --register` lists HyperDownload in
  **Open with** for `.torrent` files and in **Settings > Default apps**, and takes `magnet:` links when no other program has them;
  it never changes the program you already use for either. `--unregister` removes it all. Everything is for your account only.
- Progress, pause, resume and cancel are in rustyfiles' **Status Center**; downloads from the browser show up there too.
- **Seeding:** a torrent that has finished keeps uploading until its limit, as in aria2: `seed-ratio` (default 1.0, 0 for no ratio
  limit) and `seed-time` (minutes, default none; 0 for no seeding at all); when both are set the first one reached ends it. Give them
  with a download (`aria2.addUri`, `aria2.addTorrent`), later for one torrent with `aria2.changeOption`, or for all of them with
  `aria2.changeGlobalOption`. A torrent that is seeding answers `aria2.tellStatus` as `"active"` with everything downloaded and
  `"hdSeeding": true` (and `"seeder": "true"`, `"uploadLength"`); once its limit is reached, or when you pause or remove it, it is
  `"complete"`. A torrent stopped by its limit stays stopped after a restart until you start it again. The ratio counts what has gone
  out since the program started.
- **Watch** a video from a torrent while it downloads: it plays in DirectLook from the parts already there.

## The browser extension (Chrome and Edge)

The extension hands the browser's downloads to HyperDownload. It is **not in the Chrome Web Store or Edge Add-ons yet**, and it is
not inside the add-on that rustyfiles installs. Until it is in the stores, load it by hand:

1. Install HyperDownload from rustyfiles first (step 1 above): that also tells Chrome and Edge where HyperDownload is.
2. Download this repository as a ZIP (**Code › Download ZIP**, or
   [this link](https://github.com/gelenmedya/hyperdownload/archive/refs/heads/main.zip)) and unzip it.
3. Open `chrome://extensions` (or `edge://extensions`), switch on **Developer mode**, click **Load unpacked** and choose the
   `extension` folder from the unzipped files.

**Right-click** a link, an image, a video or an audio file and choose **Download with HyperDownload** to send just that one (with the
page it was on and the site's cookies, as for the browser's own downloads, even when the extension is switched off or the site is in
the list left to the browser). A magnet link in a page works the same way.

Small files, sites you exclude in the extension's pop-up, downloads that answer a posted form and links clicked with **Alt** held
stay with the browser.

## The browser extension for Firefox

The same extension runs in Firefox 140 or newer. It is **not on addons.mozilla.org yet**, so for now it is loaded as a temporary
add-on (Firefox forgets it when it closes):

1. Install HyperDownload from rustyfiles, then run `hyperdownload --register` once: Firefox needs its own entry for the program
   (Chrome and Edge are told by rustyfiles, Firefox is told by this command).
2. Download `hyperdownload-<version>-firefox.zip` from the [latest release](https://github.com/gelenmedya/hyperdownload/releases/latest)
   (or make it yourself: `python tools/pack_extension.py --firefox` gives `dist/hyperdownload-firefox-<version>.zip`).
3. Open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on...** and choose that zip.

What is different in Firefox: it has no hook that holds a download until its name is known, so HyperDownload takes a download
right after the browser starts it (a small file can finish in the browser before it is taken, and then stays there), and the
site's cookies come from the window's own store (a container tab's too, for the right-click menu). Everything else is as in Chrome.

<details>
<summary><b>How it works</b></summary>

#### Downloads

- One file over several connections: it starts with four and adds one while each added connection makes the download faster, up
  to sixteen. A connection that is done with its part helps with the parts still left.
- Each piece is written in its place in the file, so there is no "joining the parts" at the end.
- Pause and resume, also after a restart; a file that changed on the server starts again instead of mixing two versions.
- The SHA-256 is checked when the site gives one, and a finished file is marked as coming from the internet (the Mark of the Web),
  as browsers do.

#### The extension

The browser's own download is paused, not cancelled, while the extension decides, so a download HyperDownload does not take goes
on in the browser where it was and a one-time link stays good. A private window's download goes with that window's cookies. When a
site refuses the link itself, HyperDownload tries once from the address the browser's download had reached (without the cookies
when that is another site). It talks to `hyperdownload.exe --native-host` through native messaging; rustyfiles registers it when
it installs the add-on (by hand: `hyperdownload --register`). While loaded unpacked its id is
`pbnficneolckhnkmpagjimjbhjahcepa`.

#### The program's interface

`hyperdownload serve` listens on `127.0.0.1` on a free port and writes the port and a secret to
`%LOCALAPPDATA%\HyperDownload\rpc.json`. `POST /jsonrpc` takes aria2's JSON-RPC (`aria2.addUri`, `aria2.addTorrent`,
`aria2.tellStatus`, `aria2.pause`, `aria2.unpause`, `aria2.remove`, `aria2.changeOption` with `select-file`, ...), with
`"token:<secret>"` as the first parameter. HyperDownload's own calls: `hd.choices` and `hd.choose` (a torrent's file list waiting
for a choice) and `hd.streamUrl` (a torrent's file to play while it downloads). Requests from web pages (with an `Origin`) and for
another host name are refused.

#### Project layout

| Path | What |
|---|---|
| `crates/hd-engine` | The HTTP/HTTPS engine: pieces, connections, pause, resume |
| `crates/hd-torrent` | Torrents and magnet links, and watching while downloading: librqbit, the buffer, the local stream, subtitles, audio |
| `crates/hyperdownload` | The program rustyfiles starts: both engines behind the aria2-compatible JSON-RPC interface |
| `extension/` | The Chrome and Edge extension (Manifest V3) |
| `vendor/librqbit` | [librqbit](https://github.com/ikatson/rqbit) 9.1.0 (Apache-2.0) with a few patches, listed in `vendor/librqbit/TORWATCH.md` |

#### Build

```
cargo build --release -p hyperdownload
```

A tag like `v0.2.0` builds the x64 and ARM64 zips with their SHA-256 and publishes them as a release.

</details>

## Third-party code

- librqbit and librqbit-dualstack-sockets by Igor Katson, Apache-2.0 (`vendor/`, their notices kept there).
- The audio decoders and the container readers are crates under MIT or Apache-2.0 (see `Cargo.lock`).

## Licence

MIT, see [LICENSE](LICENSE).

<!-- windows10:start -->
## Windows 10

<p align="center"><img alt="Windows 10: tested on 22H2 x64" src="docs/windows10-tested.svg"></p>

The badge above says Windows 11. HyperDownload 0.2.1 was installed (through rustyfiles) and used by hand on **Windows 10 22H2 (build 19045), x64**, in a virtual machine, in December 2026, including the browser extension handing a real download over to the program. The Firefox extension was not tested.

**Requires the Microsoft Visual C++ 2015-2022 Redistributable (x64).** `hyperdownload.exe` imports `vcruntime140.dll`, which is not part of Windows. Without it the program does not start. A clean Windows 10 does not have it; most Windows 11 installs already do.

### Which Windows 10 versions

| Windows 10 | Status |
| --- | --- |
| 22H2 (build 19045), 64-bit | **Tested** by hand, see above |
| 1809 to 21H2 (builds 17763 to 19044), 64-bit | Not tested. The static analysis found nothing newer than build 15063, so it should work, with the visual differences below |
| Before 1809 (build 17763) | **Not supported.** Media controls need 1809, and the Setup.exe installer needs the `tar.exe` that Windows ships from build 17063 |
| 32-bit (x86) | **Not supported.** There are only x64 and ARM64 builds |
| Windows 10 on ARM64 | Not tested |
| Windows 7, 8 and 8.1 | **Not supported.** The Rust runtime these programs are built with needs Windows 10 |
| Windows 10 "N" editions without the Media Feature Pack | Run, but video and audio previews are limited (`mf*.dll` is missing) |

Windows 10 itself left mainstream support in October 2025 (only the Extended Security Updates programme continues).

### What to expect

- **Looks.** Windows 10 has no Mica and no rounded window corners, so the window border is drawn by the program and icons use Segoe MDL2 instead of Fluent. This is deliberate in the code (`rf-win/osver.rs`), not a defect.
- **Shell integration.** The context menu, the Dock, the desktop, hiding the taskbar, notifications and the Open/Save dialog depend on parts of Explorer that differ between Windows 10 and 11. The code has branches for Windows 10, but these experimental features were not part of the hand test.
- **Servers that answer 403.** A company intranet refused every request of HyperDownload with HTTP 403 while the browser's own download was good: HyperDownload sent the page, the cookies and the user agent, with a `Range` header, and nothing else. In this fork's release 0.2.1-rf.1 a 403 to that first request is asked again without `Range` (the whole file in one stream) and, if refused again, with the headers a browser adds to a link it follows (`Accept`, `Accept-Language`, `Sec-Fetch-*`). Any other answer counts at once, and a server that refuses everything fails as before after three requests. Four new engine tests cover it. **Written from the error the intranet gave, not yet checked against that intranet.**
- **SmartScreen.** The `Setup.exe` of this fork's installer is not code-signed. Windows 10 shows "Windows protected your PC": click **More info**, then **Run anyway**. Check the SHA-256 printed next to the download link first.

### How it was checked

1. **Static analysis** of the six executables and DLLs (`rustyfiles.exe`, `directlook.exe`, `hyperdownload.exe`, `inalterm.exe`, `conpty.dll`, `OpenConsole.exe`): 1,102 imported functions, 989 matched against the Windows SDK 10.0.22621 headers to get the minimum Windows version of each. None needs more than Windows 10 build 15063 (1703). The 113 without a header are the UCRT, `ProcessPrng`, internal `ntdll` and `dxva2` monitor calls, all present on Windows 10. The newest WinRT class used is the media-session manager (build 17763); without it only the media controls would fail. The Windows 11-only DWM attributes (corners, border colour, backdrop) are called with the result ignored, so on Windows 10 they do nothing.
2. **Hand test** on a Windows 10 22H2 x64 virtual machine (Hyper-V), December 2026, installing with this fork's `Setup.exe` and using each program.

Found and fixed along the way: on a clean Windows 10, `hyperdownload.exe` and `inalterm.exe` do not start without the Microsoft Visual C++ Redistributable; the fork's installer now checks for it, offers to download it from Microsoft (verifying the Microsoft signature) and skips the add-on if the user declines.

Something that does not work on your Windows 10? Please [open an issue](../../issues) with the Windows build (`winver`) and what you did.
<!-- windows10:end -->
