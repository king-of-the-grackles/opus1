# OPUS1

A minimalist music player for the terminal that plays through the Sonos speakers on your network.

![OPUS1 playing in a terminal](docs/screenshot.png)

OPUS1 finds the Sonos speakers on your network and talks to them directly. It shows what is playing with its cover,
lets you pick rooms, set volumes, skip, shuffle and like songs from the keyboard, finds and starts music from
Spotify, and takes requests in plain words, including a playlist built for you:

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

## Set it up

Install the program:

```sh
uv tool install git+https://github.com/king-of-the-grackles/opus1
```

(`pipx install git+https://github.com/king-of-the-grackles/opus1` works the same way.) Then let it tell you what
else it uses on your computer:

```sh
opus1 doctor
```

`opus1 doctor` lists everything and prints the exact command for anything that is missing. Run it again until every
line says `ok`, then start the player:

```sh
opus1
```

It opens in its own window, sized to fit. To run it inside the terminal you are already in, use `opus1 here`.

**Or let an AI coding agent do all of it.** Clone the repository, open it with your agent, and say:

> Set up OPUS1 for me. Follow AGENTS.md.

It installs everything OPUS1 uses, creates the Spotify connection with you in a browser, and checks that it all
works. You only step in where it needs you: your password for installs, signing in, and accepting terms.

OPUS1 runs on Linux with Python 3.9 or newer.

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
| `q` | quit |

The arrow keys work in the track list to begin with:

| Key | In the track list | In the room list |
|---|---|---|
| `↑` `↓` | choose a track | choose a room |
| `Enter` | play the chosen track | add the room to the music, or remove it |
| `←` `→` | volume of every room that is playing | volume of the chosen room |
| | `r` moves to the room list | `t` or `Esc` moves back to the tracks |

`tab` switches to another group of rooms when two things are playing.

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
