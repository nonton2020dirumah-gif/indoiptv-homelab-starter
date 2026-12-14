# IndoIPTV Homelab Starter

[English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

A small starter kit to run your **IndoIPTV** playlist at home:

- `docker-compose.yml` – **Threadfin** or **Dispatcharr** (pick one) to manage the playlist and expose a tuner to Plex / Emby / Jellyfin.
- `kodi/pvr.iptvsimple-settings.xml` – template for Kodi's **PVR IPTV Simple Client** (M3U + XMLTV EPG).
- `.env.example` – placeholders only. No credentials are stored in this repo.

### Free IndoIPTV tools

| Tool | Link |
| --- | --- |
| Check an M3U link | https://indoiptv.site/cek-m3u/ |
| Convert Xtream to M3U | https://indoiptv.site/xtream-ke-m3u/ |
| Indonesian XMLTV EPG | https://indoiptv.site/epg-indonesia/ |
| Free 4-hour trial | https://indoiptv.site/trial/ |

EPG feed (XMLTV, gzip): `https://raw.githubusercontent.com/nonton2020dirumah-gif/indoiptv/main/epg-id.xml.gz`

### 1. Start Threadfin or Dispatcharr

```bash
cp .env.example .env
docker compose --profile threadfin up -d      # or: --profile dispatcharr
```

Run one manager at a time. Image tags are pinned in `.env` (`fyb3roptik/threadfin:1.2.37`, `ghcr.io/dispatcharr/dispatcharr:0.34.1`).

**Threadfin**
- Web UI: `http://<host-ip>:34400/web/` (the root `/` serves HDHomeRun XML, not the UI).
- Add your IndoIPTV M3U URL and the EPG feed above as sources in the web UI.
- Tuner limit: `Settings > General > Number of Tuners`, plus `Tuner / Streams` under `Playlist`. Set both to match your IndoIPTV plan (1–3 devices, same household).

**Dispatcharr**
- Web UI: `http://<host-ip>:9191`. Create the admin account on first start, then add your M3U and the EPG feed.

### 2. Kodi (PVR IPTV Simple Client)

1. Kodi: *Add-ons > My add-ons > PVR clients > PVR IPTV Simple Client > Configure > Add instance*.
2. **General**: Location = *Remote Path (Internet address)*, paste your M3U URL.
3. **General > Playlist auto refresh (Auto refresh mode)**: `Once per day` (or `Disabled`).
4. **EPG Settings**: Location = *Remote Path*, URL = the EPG feed above.
5. If programme times are shifted, set **EPG time shift** (WIB +7, WITA +8, WIT +9).
6. Restart Kodi.

`kodi/pvr.iptvsimple-settings.xml` lists the same values if you prefer to install the file by hand (Kodi closed; see the comments inside).

### Fair use and support

- One subscription supports **up to 3 concurrent devices on one household network**.
- Channel availability can change over time.
- Support on Telegram: **@indoiptvbot**
- Website: https://indoiptv.site · Player: https://nontontv.online

Never commit your playlist URL or credentials. `.env` and `data/` are git-ignored.

---

## Bahasa Indonesia

Starter kit untuk menjalankan playlist **IndoIPTV** di rumah:

- `docker-compose.yml` – **Threadfin** atau **Dispatcharr** (pilih salah satu) untuk mengelola playlist dan menyediakan tuner untuk Plex / Emby / Jellyfin.
- `kodi/pvr.iptvsimple-settings.xml` – template **PVR IPTV Simple Client** Kodi (M3U + EPG XMLTV).
- `.env.example` – hanya placeholder. Tidak ada kredensial di repo ini.

### Alat gratis IndoIPTV

| Alat | Tautan |
| --- | --- |
| Cek link M3U | https://indoiptv.site/cek-m3u/ |
| Xtream ke M3U | https://indoiptv.site/xtream-ke-m3u/ |
| EPG XMLTV Indonesia | https://indoiptv.site/epg-indonesia/ |
| Trial gratis 4 jam | https://indoiptv.site/trial/ |

Feed EPG (XMLTV, gzip): `https://raw.githubusercontent.com/nonton2020dirumah-gif/indoiptv/main/epg-id.xml.gz`

### 1. Jalankan Threadfin atau Dispatcharr

```bash
cp .env.example .env
docker compose --profile threadfin up -d      # atau: --profile dispatcharr
```

Jalankan satu manager saja. Versi image dikunci di `.env` (`fyb3roptik/threadfin:1.2.37`, `ghcr.io/dispatcharr/dispatcharr:0.34.1`).

**Threadfin**
- Web UI: `http://<IP-host>:34400/web/` (alamat root `/` menampilkan XML HDHomeRun, bukan UI).
- Tambahkan URL M3U IndoIPTV dan feed EPG di atas lewat web UI.
- Batas tuner: `Settings > General > Number of Tuners`, ditambah `Tuner / Streams` di bagian `Playlist`. Samakan dengan paket IndoIPTV Anda (1–3 perangkat, satu rumah).

**Dispatcharr**
- Web UI: `http://<IP-host>:9191`. Buat akun admin saat pertama kali dibuka, lalu tambahkan M3U dan feed EPG.

### 2. Kodi (PVR IPTV Simple Client)

1. Kodi: *Add-ons > My add-ons > PVR clients > PVR IPTV Simple Client > Configure > Add instance*.
2. **General**: Location = *Remote Path (Internet address)*, tempel URL M3U Anda.
3. **General > Playlist auto refresh (Auto refresh mode)**: `Once per day` (atau `Disabled`).
4. **EPG Settings**: Location = *Remote Path*, URL = feed EPG di atas.
5. Jika jam acara bergeser, atur **EPG time shift** (WIB +7, WITA +8, WIT +9).
6. Restart Kodi.

`kodi/pvr.iptvsimple-settings.xml` berisi nilai yang sama jika Anda ingin memasang file secara manual (Kodi ditutup; lihat komentar di dalam file).

### Pemakaian wajar dan bantuan

- Satu langganan mendukung **hingga 3 perangkat bersamaan dalam satu jaringan rumah**.
- Ketersediaan channel dapat berubah dari waktu ke waktu.
- Bantuan via Telegram: **@indoiptvbot**
- Situs: https://indoiptv.site · Player: https://nontontv.online

Jangan pernah meng-commit URL playlist atau kredensial. `.env` dan `data/` sudah masuk `.gitignore`.
