# Setting up OPUS1: instructions for an AI agent

You are helping a person install and set up OPUS1, a terminal music player for the Sonos speakers on their network.
The goal is a complete setup: everything `opus1 doctor` checks is installed and working, so the player looks and
behaves as it does in the README. Do all of it yourself, in the order below. Only stop where a step is marked
**the person does this**, or where a ground rule says to ask.

## Ground rules

- **Never type, read or handle a password, a verification code or a client secret.** If a page asks for one, stop and
  ask the person to do it.
- **Never accept terms, agreements or permission screens for the person.** Show them what the page says and let them
  click, or get a clear yes from them for that specific screen first.
- **Say what you are about to install before any `sudo` command.** The password prompt is the person's approval:
  never work around it, and if you cannot type the password, give them the exact command to run.
- Do not put the Spotify client id, or anything else from their account, in a file in this repository.
- `opus1 doctor` is the source of truth for what is missing. Run it again after each fix.

## 1. Install the player

From the repository's folder, install it as a command. Use whichever of these tools the computer has:

```sh
uv tool install .        # or: pipx install .
opus1 doctor
```

If neither `uv` nor `pipx` is installed, install `uv` (`curl -LsSf https://astral.sh/uv/install.sh | sh`) and try
again. If `opus1` is not found afterwards, the tool's bin folder (usually `~/.local/bin`) is not on the person's
`PATH`: tell them, and add it to their shell profile if they agree.

## 2. Install everything `doctor` reports as MISSING

Every line starts with `ok` or `MISSING`, and each `MISSING` line carries the command that fixes it. Install all of
them; none is optional. Work down the list, run the command, then run `opus1 doctor` again.

- **Packages (ImageMagick, secret-tool, Ghostty):** these use the system package manager and need `sudo`. Tell the
  person what you are about to install, then run it. If you cannot type their password, give them the one command
  to run and wait.
- **Nerd Font:** install it, then set it as the font of the terminal OPUS1 will run in (for Ghostty, the line
  `font-family = "JetBrainsMono Nerd Font"` in `~/.config/ghostty/config`). This changes how their terminal looks,
  so tell them first.
- **The `claude` command:** run the installer `doctor` prints. **The person does this:** signing in, by running
  `claude` once.
- **No Sonos speaker answered:** the computer is not on the speakers' network, or a firewall blocks outgoing
  connections to port 1400. This one you cannot install; work it out with the person.
- **Spotify is connected:** that is step 3.

## 3. Connect Spotify (needs Spotify Premium)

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
7. The command prints "Spotify is connected." Run `opus1 doctor`: every line should now say `ok`.

If port 8888 is in use, the command says so; find what is using it and ask the person before stopping it.

## 4. Check that it works

These change nothing:

```sh
opus1 status
opus1 chat --dry "turn the volume down a little"
```

Then tell the person to run `opus1 window`, which opens the player in a new terminal window of the right size, and
show them the keys in the README. On a tiling window manager the window is tiled like any other; they can float it. Do not start, stop or change their music to test, unless they ask you to: it plays in their
home.

## If something goes wrong

- **Chat says the model did not answer:** run `claude -p "hello"` to see whether the `claude` command is signed in.
- **"Spotify said no" with a message about scope:** the sign-in predates a newer permission. Run
  `opus1 spotify-login` again; it reuses the saved client id.
- **Songs skip one after another with no sound:** the same Spotify account has probably started playing on another
  device, which takes the stream away from the speakers.
- **No cover art:** check that ImageMagick is installed, and that the window is at least 72 columns wide.
