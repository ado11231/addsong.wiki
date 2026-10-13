<h1 align="center">addsong</h1>

* addsong takes a song name or a YouTube link, downloads the song, tags it, and puts it in Apple Music.
* This wiki is a map. Every doc lives in the [repository](https://github.com/ado11231/addsong/tree/main/docs), and the links here point there, so there is only one copy to keep current.
* The sidebar links every doc and section.

## Contents

1. [Start Here](#start-here)
2. [Find The Right Doc](#find-the-right-doc)
3. [Common Questions](#common-questions)
4. [Project Links](#project-links)

## Start Here

1. Install addsong with `pipx install addsong`. You also need yt-dlp and ffmpeg. The steps are in the [README](https://github.com/ado11231/addsong#installation).
2. Open Apple Music once, so its watched folder exists.
3. Run `addsong "song name"`. Press `Enter` to add the song, `E` to edit the artist or title, or `S` to skip.

## Find The Right Doc

| If You Want To Know | Read |
| --- | --- |
| How to install and update | [README](https://github.com/ado11231/addsong#installation) |
| Every command and flag | [Commands](https://github.com/ado11231/addsong#commands) and [Flags](https://github.com/ado11231/addsong#flags) |
| What addsong does, and what is planned | [Features](https://github.com/ado11231/addsong/blob/main/docs/FEATURES.md) |
| Which settings exist | [Settings](https://github.com/ado11231/addsong/blob/main/docs/FEATURES.md#settings) |
| How the code is organized | [Architecture](https://github.com/ado11231/addsong/blob/main/docs/ARCHITECTURE.md) |
| How to publish a release | [Release](https://github.com/ado11231/addsong/blob/main/docs/RELEASE.md) |
| How to write or change the docs | [Docs Guide](https://github.com/ado11231/addsong/blob/main/docs/README.md) |

## Common Questions

| Question | Answer |
| --- | --- |
| Do I need an Apple account or API key? | No. addsong puts the file in a folder Apple Music watches. See [Handing Off To Apple Music](https://github.com/ado11231/addsong/blob/main/docs/ARCHITECTURE.md#handing-off-to-apple-music). |
| The song did not show up in Apple Music. Why? | Make sure the Music app is open. It adds files from the watched folder on its own. See [Where Songs Go](https://github.com/ado11231/addsong/blob/main/docs/FEATURES.md#where-songs-go). |
| It says the watched folder was not found. What do I do? | Open Apple Music once so it makes the folder, or set `ADDSONG_WATCH_DIR`. See [Settings](https://github.com/ado11231/addsong/blob/main/docs/FEATURES.md#settings). |
| Why was a song skipped? | It is already in your history. Use `--reimport` to add it again. See [Skipping Songs You Have](https://github.com/ado11231/addsong/blob/main/docs/FEATURES.md#skipping-songs-you-have). |
| How do I get new songs from a playlist? | `addsong subscribe "<link>"`, then `addsong sync`. See [Playlists You Follow](https://github.com/ado11231/addsong/blob/main/docs/FEATURES.md#playlists-you-follow). |
| The artist or title is wrong. Can I fix it? | Yes. Press `E` at the review, or use `--review` for playlists. See [Song Details](https://github.com/ado11231/addsong/blob/main/docs/FEATURES.md#song-details). |
| Does it work on Windows and Linux? | Yes. On Windows it uses the Apple Music app or iTunes. On Linux it saves files to `~/Music/addsong`. See [Where Songs Go](https://github.com/ado11231/addsong/blob/main/docs/FEATURES.md#where-songs-go). |
| Why does a download fail right away? | The video is private, removed, region locked, or age restricted. See [Errors And Retries](https://github.com/ado11231/addsong/blob/main/docs/ARCHITECTURE.md#errors-and-retries). |

## Project Links

| Link | What It Has |
| --- | --- |
| [PyPI](https://pypi.org/project/addsong/) | The published package for `pipx install addsong`. |
| [Tags](https://github.com/ado11231/addsong/tags) | Every released version. |
| [Issues](https://github.com/ado11231/addsong/issues) | Bugs and planned work. |
