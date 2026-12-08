# OPUS1

A minimalist music player for the terminal that plays through the Sonos speakers on your network.

![OPUS1 playing in a terminal](docs/screenshot.png)

OPUS1 is one Python file with no packages to install. It works with Sonos speakers only, and only those on the same
network as your computer: it finds them there and talks to them directly. It does not play through the computer's
own speakers, Bluetooth speakers or other brands. It shows what is playing with its cover, and lets you pick rooms, set volumes, skip, shuffle and like songs from the keyboard. Add a
Spotify sign-in and it can find and start music. Add a language model and you can ask for things in plain words,
including a playlist built for you:

```
/ play my road trip playlist
/ add the dining room and turn it down a little
/ create a playlist based on Chris Cornell from Audioslave
```

## What it does

- **Now playing:** title, artist, album, progress and cover art (a real picture in Ghostty and kitty).
- **Rooms:** add or remove rooms from the music, and set each room's volume.
- **Playback:** play, pause, skip, shuffle, and jump to any track in the list.
- **Spotify:** start your playlists, search for playlists, albums, songs and artists, start an artist's radio
  station, like the song that is playing, and play any pasted Spotify link.
- **Chat:** press `/` and type what you want. A language model turns it into the player's own actions and nothing else.
- **Playlists built for you:** name an artist, band, genre or mood. For an artist the picks come from real
  connections (other bands and side projects, deep cuts, guest appearances, bandmates and producers), each with its
  reason shown while it plays. The playlist is saved to your Spotify account as a private playlist.

## What you need

| | Needed for | Required? |
|---|---|---|
| Linux, Python 3.9 or newer | everything | yes |
| One or more Sonos speakers on the same network as this computer | everything | yes |
| ImageMagick | cover art | optional |
| Ghostty or kitty | cover art as a real picture (other terminals get coloured blocks) | optional |
| A [Nerd Font](https://www.nerdfonts.com) in the terminal | logos and solid play and pause icons | optional |
| `secret-tool` and a desktop keyring | the Spotify sign-in | optional |
| A Spotify Premium account and your own Spotify developer app | finding and starting music | optional |
| The [`claude` command](https://claude.com/claude-code), signed in | chat and playlist building | optional |

macOS is untested. The speaker controls should work there; the Spotify sign-in is stored with `secret-tool`, which
macOS does not have.

## Install

```sh
git clone https://github.com/king-of-the-grackles/opus1.git
cd opus1
mkdir -p ~/.local/bin && ln -sf "$PWD/opus1" ~/.local/bin/opus1
opus1 doctor
```

`opus1 doctor` checks everything in the table above and prints the exact command for anything that is missing. Then:

```sh
opus1
```

**Using an AI coding agent?** Point it at [AGENTS.md](AGENTS.md). It can install what is missing and walk you
through the Spotify steps in a browser, stopping wherever you have to sign in or accept terms yourself.

## Connect Spotify

Spotify requires each person to use their own developer app; an app in development mode only works for its owner
and needs Spotify Premium. It is free and takes about five minutes.

1. Open <https://developer.spotify.com/dashboard> and sign in. Accept the developer terms if asked.
2. Choose **Create app**. Any name and description will do.
3. Set **Redirect URI** to exactly `http://127.0.0.1:8888/callback` and add it.
4. Tick the agreement box and save.
5. Copy the app's **Client ID** (you do not need the client secret).
6. Run `opus1 spotify-login <client id>`, and press **Agree** on the page that opens.

OPUS1 asks for permission to see and control playback, read your playlists, read and change your Liked Songs, and
create private playlists. The sign-in is kept in your desktop keyring, never in a file. `opus1 spotify-logout`
forgets it.

## Keys

| Key | Does |
|---|---|
| `/` | chat: type a request, or paste a Spotify link |
| `space` | play or pause |
| `[` `]` | previous and next track |
| `l` | like the playing song (again to undo) |
| `s` | shuffle on and off |
| `t` | move into the track list; arrows choose, Enter plays, Esc goes back |
| `↑` `↓` | choose a room |
| `Enter` | add the chosen room to the music, or remove it |
| `←` `→` | volume of the chosen room |
| `tab` | switch to another group of rooms |
| `q` | quit |

The same requests work from a shell: `opus1 chat "pause"`. Add `--dry` to see what a request would do without doing it.

## Good to know

- **Radio stations only skip forward**, and have no track list. That is a rule of Spotify's stations on Sonos. To get
  a radio or made-for-you playlist with its tracks, copy its link in the Spotify app (Share, then Copy link) and paste
  it after `/`.
- **Shuffle and the track list** work for music started from OPUS1. Music started in the Spotify app is controlled
  by that app.
- **Building a playlist takes a minute or more.** Progress shows on the bottom line and the music keeps playing.
- **Spotify hides some things from apps like this one**, including its own radio and made-for-you playlists in
  search, and other people's playlists' contents.
- **Settings** are environment variables: `OPUS1_CHAT_MODEL`, `OPUS1_PLAYLIST_MODEL`, `OPUS1_ART` (`image`, `blocks`
  or `off`) and `OPUS1_ICONS` (`on` or `off`).

## Privacy

Everything runs on your computer. Requests go to three places and nowhere else:

- **Your Sonos speakers**, on your own network.
- **Spotify**, with your own app and sign-in, for search, playlists, likes and cover pictures.
- **The language model**, only when you use chat or build a playlist. It is sent your request, the names and volumes
  of your rooms, the song that is playing, the names of your playlists and, when building from a playlist, that
  playlist's songs. It is given no tools and can only answer with the player's own actions.
  Song and playlist names, which other people write, are passed to it as quoted data, and anything that changes your
  Spotify account (liking a song, creating a playlist) happens only when your own words asked for it.

## Using another language model

Chat and playlist building both go through one function, `ask_model`. To use a different model or provider, change
that function; everything else stays the same.

## Tests

```sh
python3 -m unittest discover tests
```

The tests run against stand-in speakers and never touch real ones, Spotify or your keyring.

## Disclaimer and licence

OPUS1 is an independent project. It is not affiliated with or endorsed by Sonos or Spotify, and it uses the
speakers' local controls, which Sonos does not officially document. MIT licence; see [LICENSE](LICENSE).
