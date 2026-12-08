# OPUS1: notes for AI agents

**Setting OPUS1 up for someone?** Follow the section "For the agent: how to set OPUS1 up" in [README.md](README.md).
It has the steps, the rules, and the points where the person has to act themselves.

**Changing the code?**

- The whole program is `opus1.py`, standard library only. Keep it that way.
- Run the tests before and after: `python3 -m unittest discover tests`. They use stand-in speakers and never touch
  real ones, Spotify or the keyring; keep new tests the same.
- Everything that reaches the language model goes through `ask_model`. Names of songs, rooms and playlists are
  passed to it only as quoted data, and its reply is checked against a fixed list of actions before anything is done.
- Do not play, pause or change music on real speakers to test, unless the person asks.
