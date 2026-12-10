# OPUS1

**Your music, in every room, from one small window.**

A minimalist music player for the terminal that plays through the Sonos speakers on your network.

![OPUS1 playing a playlist it built, with the cover, the track list and the rooms](docs/player.png)

## Features

### Just ask

Press `/` and type what you want, the way you would say it. OPUS1 starts the music, moves it between rooms, sets
the volume and builds the playlist. No menus to learn.

```
/ play my road trip playlist
/ add the dining room and turn it down a little
/ create a playlist based on Chris Cornell from Audioslave
/ create a playlist with contrasting popular 80's genres
```

### Playlists with a point of view

Ask for a playlist in your own words and OPUS1 builds it. Name an artist and it works from the real connections
around them: the other bands they played in, the deep cuts, the guest appearances, the producers and bandmates.
Name a genre, a mood or an era and it picks what belongs. Every song shows why it is there while it plays (the
amber line under the artist), and the playlist is saved to your Spotify account.

Say "from my liked songs" or "based on my favorites" and it works from your Liked Songs. `opus1 builds` shows how
the last playlists came out: the request, the songs kept, and every pick that was dropped and why.

The music does not run out. When a playlist or album you started from OPUS1 is three songs from its end, more songs
that fit are added behind it, each with its reason. Press `e` to switch that off or back on.

**1. Ask.**

![A request for a playlist typed into OPUS1](docs/playlist-request.png)

**2. It builds while the music keeps playing.**

![OPUS1 building a playlist, with progress on the bottom line](docs/playlist-building.png)

**3. It plays, with the reason for each song.**

![The finished playlist playing in OPUS1](docs/playlist-built.png)

### Find anything

Ask for a playlist, an album, a song or an artist's radio station and pick from what comes back, or paste any
Spotify link to play it.

![Search results in OPUS1](docs/search.png)

### The whole house in one glance

Every room, what is playing, and how loud. Press `r` to add a room, drop a room or set its volume, or turn the
whole house down from the track list with one key.

![The room list in OPUS1](docs/rooms.png)

### Everything on the keyboard

Play, pause, skip, shuffle, jump to any track, like the song that is playing.

## Set it up

Give this repository to your AI coding agent and ask it to set OPUS1 up:

> Set up OPUS1 for me: https://github.com/king-of-the-grackles/opus1

It does the installing and the configuring. You step in only where it needs you: your password for installs, signing
in, and accepting terms. The rest of this section is written for the agent.

### For the agent: how to set OPUS1 up

You are setting OPUS1 up for the person you are working with. The goal is a complete setup: every line of
`opus1 doctor` says `ok`, so the player looks and works as it does in the pictures above. Do all of it yourself, in
this order. Stop only where a step says **the person does this**, or where a rule below says to ask.

**Rules**

- Never type, read or handle a password, a verification code or a client secret. If a page or prompt asks for one,
  stop and ask the person to do it.
- Never accept terms, agreements or permission screens for the person. Show them what the page says and let them
  click, or get a clear yes from them for that specific screen first.
- Say what you are about to install before any `sudo` command. The password prompt is the person's approval: never
  work around it, and if you cannot type the password, give them the exact command to run.
- Do not write the Spotify client id, or anything else from their account, into a file in this repository.
- Do not start, stop or change their music to test, unless they ask. It plays in their home.

**1. Install the program**

```sh
uv tool install git+https://github.com/king-of-the-grackles/opus1
```

`pipx install git+https://github.com/king-of-the-grackles/opus1` works the same way. If neither tool is installed,
install `uv` first (`curl -LsSf https://astral.sh/uv/install.sh | sh`). If `opus1` is not found afterwards, the
tool's bin folder, usually `~/.local/bin`, is not on the person's `PATH`: tell them, and add it to their shell
profile if they agree. OPUS1 runs on Linux and macOS with Python 3.9 or newer.

**2. Install everything `opus1 doctor` reports as MISSING**

```sh
opus1 doctor
```

Every line starts with `ok` or `MISSING`, and each `MISSING` line carries the command that fixes it. Install all of
them. Work down the list, run the command, then run `opus1 doctor` again.

- **ImageMagick, secret-tool, Ghostty:** these come from the system package manager and need `sudo`.
- **Nerd Font:** install it, then set it as the font of the terminal OPUS1 runs in. For Ghostty that is the line
  `font-family = "JetBrainsMono Nerd Font"` in `~/.config/ghostty/config`. This changes how their terminal looks,
  so tell them first.
- **The `claude` command:** run the installer that `doctor` prints. **The person does this:** signing in, by
  running `claude` once.
- **No Sonos speaker answered:** the computer is not on the speakers' network, or a firewall blocks outgoing
  connections to port 1400. Work it out with the person.
- **Spotify is connected:** that is step 3.

**3. Connect Spotify**

Spotify has each person use their own developer app. It is free, takes about five minutes, and needs Spotify Premium.
If you can drive a browser, do this with the person; if not, read them these steps and wait.

1. Open <https://developer.spotify.com/dashboard>.
   - **The person does this:** signing in to Spotify.
   - **The person does this:** accepting the Spotify Developer Terms, if the page shows them.
2. Choose **Create app** and fill the form:
   - App name: `OPUS1`
   - App description: `Terminal music player for my Sonos speakers`
   - Redirect URI: `http://127.0.0.1:8888/callback` (exactly this; then press **Add**)
   - Leave the website empty.
3. **The person does this:** ticking "I understand and agree with Spotify's Developer Terms of Service and Design
   Guidelines" and pressing **Save**.
4. Read the **Client ID** from the app's page. It is 32 letters and digits. Leave the client secret alone; it is not
   used.
5. Run `opus1 spotify-login <client id>` in a terminal you can keep open. It prints an address and waits up to ten
   minutes. Set `OPUS1_NO_BROWSER=1` if you want to open the address in a browser you control.
6. **The person does this:** pressing **Agree** on the Spotify page. It asks to see and control playback, read
   their playlists, read and change their Liked Songs, and create private playlists.
7. The command prints "Spotify is connected." The sign-in is kept in the desktop keyring (the Keychain on a Mac), never in a file;
   `opus1 spotify-logout` forgets it.

If port 8888 is in use, the command says so. Find what is using it and ask the person before stopping it.

**4. Check it, then hand it over**

```sh
opus1 doctor                                         # every line should say ok
opus1 status                                         # what is playing, and in which rooms
opus1 chat --dry "turn the volume down a little"     # shows what a request would do, and does nothing
```

Then tell the person to run `opus1`. It opens the player in its own window, sized to fit. Show them the keys below.

**If something goes wrong**

- **Chat says the model did not answer:** run `claude -p "hello"` to see whether the `claude` command is signed in.
- **"Spotify said no" with a message about scope:** the sign-in predates a newer permission. Run
  `opus1 spotify-login` again; it reuses the saved client id.
- **Songs skip one after another with no sound:** the same Spotify account has probably started playing on another
  device, which takes the stream away from the speakers.
- **No cover art:** check that ImageMagick is installed and that the window is at least 72 columns wide.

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
