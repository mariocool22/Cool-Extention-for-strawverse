# Cool Extensions for StrawVerse

Custom scraper extensions for [StrawVerse](https://github.com/TheYogMehta/StrawVerse).

Includes scrapers for Asian dramas, movies, multi-language dubbed anime, ecchi, and hentai manga/anime. Built with direct HLS (`.m3u8`) and MP4 streams, automatic headers for CDN bypass, and strict search filtering.

## Repository Layout

Each extension's JavaScript file and matching icon are kept in the repository root because the marketplace manifest refers to them by name.

```text
.
├── marketplace.json
├── <extension>.js
├── <extension>.ico
├── README.md
├── DISCLAIMER.md
└── LICENSE
```

---

## How to Add This Repository to StrawVerse

1. Open **StrawVerse**.
2. Go to **Settings** > **Marketplace** (or **Extensions**).
3. Click **+ Add Repo**.
4. Paste the repository URL:
   ```text
   https://github.com/mariocool22/Cool-Extention-for-strawverse
   ```
5. Click **Install** on any extension you want.

---

## Extensions

The versions and enabled/disabled states below are taken from `marketplace.json`.

### Movies & TV Shows

| Extension | Version | Status | Description |
|:---|:---:|:---:|:---|
| **Bingr** | `1.0.4` | Active | Multi-mirror movie and TV streaming across Bingr domains with high-speed HLS playback. |
| **Cinejoy** | `1.0.12` | Active | Movies and TV shows with multiple servers and subtitles. |
| **DramaCool** | `1.0.9` | Active | Asian dramas, K-dramas, and movies with Vidmoly and Vidbasic playback. |
| **HDHub4u** | `1.0.12` | Active | Bollywood, Hollywood, and web series in Hindi dubbed and dual audio. |
| **Kaidrama** | `1.0.6` | Active | Korean, Chinese, and Asian dramas and movies with English subtitles. |

### Anime Streams

| Extension | Version | Status | Description |
|:---|:---:|:---:|:---|
| **1HAnime** | `1.0.13` | Active | Hentai anime video streaming with multi-server playback and tag search. |
| **AnimeSalt** | `1.0.10` | Active | Multi-server Hindi, Tamil, Telugu, English, and Japanese dubbed/subbed anime. |
| **HanimeTV** | `1.0.8` | Disabled | Legacy hentai video scraper. |
| **HentaiTV** | `1.0.13` | Active | Hentai anime video streaming with subtitles and search. |
| **Re:ANIME** | `1.0.6` | Active | High-definition anime streaming with subbed and dubbed multi-server playback. |

### Manga & Doujinshi Readers

| Extension | Version | Status | Description |
|:---|:---:|:---:|:---|
| **AsmHentai** | `1.0.3` | Active | Hentai manga and doujinshi reader. |
| **Hentai2Read** | `1.0.4` | Active | Serialized hentai manga and comic reader. |
| **HentaiEra** | `1.0.3` | Active | Hentai manga reader with thumbnail previews. |
| **HentaiForce** | `1.0.4` | Active | Hentai manga and doujinshi reader. |
| **HentaiFox** | `1.0.3` | Active | Hentai manga and doujinshi reader with tag search. |
| **HentaiRox** | `1.0.3` | Active | Hentai manga and doujinshi reader. |
| **Hitomi** | `1.0.4` | Active | Hentai manga and doujinshi reader with tag search. |
| **ImHentai** | `1.0.3` | Active | Hentai manga and doujinshi reader with gallery search. |
| **NHentai.net** | `1.0.3` | Active | Hentai manga and doujinshi reader with tag filtering. |
| **NHentai.xxx** | `1.0.3` | Active | Hentai manga and doujinshi reader mirror. |
| **SimplyHentai** | `1.0.3` | Active | Hentai doujinshi and manga reader. |

---

## Technical Details

- **Direct HLS & MP4 Streams**: Extracts direct `.m3u8` playlists and `.mp4` video files so MPV plays without proxy buffering timeouts.
- **Strict Search Matching**: Filters out partial and stop-word matches so searching a title only returns what was queried.
- **Header Rules**: Attaches required `Referer`, `Origin`, and `User-Agent` headers to bypass CDN hotlink protections.

---

## Contributing

1. Fork this repository.
2. Create your branch (`git checkout -b feature/new-scraper`).
3. Follow the StrawVerse extension format (`SearchAnime`, `AnimeInfo`, `fetchEpisodeSources`, `headerRules`).
4. Commit and open a Pull Request.

---

## License

MIT
