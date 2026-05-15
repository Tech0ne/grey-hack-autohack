# grey-hack-autohack

Automaticly find exploits, and exploit them

---

Used on the game [Grey Hack](https://store.steampowered.com/app/605230?snr=5000_5100__)

Automaticly attack the library, and find the exploits

## How to build

For some reason, my implementation of mkdir doesn't seem to work.

Thus, you need to `mkdir autohack_cache` on your most comon dir (probably your home) to not need to re run the entire scan every time

Then, simply open the code editor, paste the code found on the [autohack.src](https://github.com/Tech0ne/grey-hack-autohack/blob/main/autohack.src), and compile it (into `/bin/autohack` for example)

## Usage

`autohack <ip> [ip] [ip] [...]`
