# Setting up OPUS1: instructions for an AI agent

You are helping a person install and set up OPUS1, a terminal music player. It works only with Sonos speakers that
are on the same network as the computer; if the person has no Sonos speakers, say so and stop. Do the steps below in
order. Do as much as you can yourself, and stop at the points marked **the person does this**.

## Ground rules

- **Never type, read or handle a password, a verification code or a client secret.** If a page asks for one, stop and
  ask the person to do it.
- **Never accept terms, agreements or permission screens for the person.** Show them what the page says and let them
  click, or get a clear yes from them for that specific screen first.
- **Ask before running anything with `sudo`,** and say what it installs. If you cannot enter the sudo password, give
  the person the exact command to run.
- Do not put the Spotify client id, or anything else from their account, in a file in this repository.
- `opus1 doctor` is the source of truth for what is missing. Run it again after each fix.

## 1. Install the player

```sh
mkdir -p ~/.local/bin && ln -sf "$PWD/opus1" ~/.local/bin/opus1
opus1 doctor
```

If `~/.local/bin` is not on the person's `PATH`, tell them and add it to their shell profile if they agree.

## 2. Fix what `doctor` reports

Each line starts with `ok`, `MISSING` or `optional`, and a missing thing comes with the command that installs it.

- **MISSING lines must be fixed.** "No Sonos speaker answered" means the computer is not on the speakers' network, or
  a firewall blocks outgoing connections to port 1400.
- **Optional lines:** install them unless the person says no. They are small and make the player much better:
  - ImageMagick, for cover art.
  - `secret-tool` (package `libsecret` or `libsecret-tools`), for the Spotify sign-in.
  - A Nerd Font, for the logos. Installing a font and setting it in the terminal changes how their terminal looks,
    so ask first.
  - The `claude` command, for chat and playlist building. The person signs in to it themselves.

## 3. Connect Spotify (optional, needs Spotify Premium)

Each person needs their own Spotify developer app. If you can drive a browser, do this with them; if not, give them
the README section "Connect Spotify" and wait.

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
4. Read the **Client ID** from the app's page. It is 32 letters and digits. Leave the client secret alone: it is not
   used.
5. Run `opus1 spotify-login <client id>` in a terminal you can keep open. It prints an address and waits up to ten
   minutes. Set `OPUS1_NO_BROWSER=1` if you want to open the address in a browser you control.
6. **The person does this:** pressing **Agree** on the Spotify page. It asks to see and control playback, read
   their playlists, read and change their Liked Songs, and create private playlists.
7. The command prints "Spotify is connected." Run `opus1 doctor` to confirm.

If port 8888 is in use, the command says so; find what is using it and ask the person before stopping it.

## 4. Check that it works

These change nothing:

```sh
opus1 status
opus1 chat --dry "turn the volume down a little"
```

Then tell the person to run `opus1` in a terminal about 100 columns wide and 16 rows tall or larger, and show them
the keys in the README. Do not start, stop or change their music to test, unless they ask you to: it plays in their
home.

## If something goes wrong

- **Chat says the model did not answer:** run `claude -p "hello"` to see whether the `claude` command is signed in.
- **"Spotify said no" with a message about scope:** the sign-in predates a newer permission. Run
  `opus1 spotify-login` again; it reuses the saved client id.
- **Songs skip one after another with no sound:** the same Spotify account has probably started playing on another
  device, which takes the stream away from the speakers.
- **No cover art:** check that ImageMagick is installed, and that the window is at least 72 columns wide.
