
- [dvd-helper](./dvd-helper) : Got a bunch of `.VOB` and other files from a DVD? Don't care about the menu/chapter stuff? Don't wanna spend 25 minutes figuring out the arcane `ffmpeg` invocations? `dvd-helper.sh --delete-parts --name=extras.mkv VTS_02_*.VOB`
- [incoming-port-listener](./incoming-port-listener) : Want to know if your ISP is blocking incoming connections on common ports like 80 or 25? Need to verify port forwarding actually works? `sudo ./incoming-port-tester --ports 80-443 --tcp-only --target YOUR_EXTERNAL_IP`
- [fdd-bench](./fdd-bench) : See how fast your flash drive is. Avoid caching & buffers. Watch the speed graph reach a plateau (thermal throttle is pretty common).
- [cursor-search](./cursor-search) : `cursor search-fzf -i nvme` will bring up an fzf of all your cursor-agent transcript files that match "nvme" (with `-i`/`--ignore-case` passed to `rg`). Needs some kind of `resume` subcommand. PRs welcome.
- [gcp-tts](./gcp-tts) : If you're logged into gcp and can `gcloud` this will handhold you through tts and long-running tts (which needs a bucket with permissions) and everything in between. It can set up a new project to encapsulate all this if you have cloudbilling enabled on your current/default project.
- [deterministic-ed25519](./deterministic-ed25519) : Generate a keypair from passphrase - `./seedkey.sh generate "hunter2" ~/.ssh/id_ed25519`
- [spotify-yoink](./spotify-yoink) : No clever tricks brute force Spotify episode downloader. Runs at 1x time in a containerized browser. `./spotify-yoink.sh rip "https://open.spotify.com/episode/..."`
- [namedotcom-dns](./namedotcom-dns) : Manage DNS records via name.com API. e.g. - `./namedotcom-dns.sh dyndns datacenter1.sites example.com`
- [erasure-calc](./erasure-calc) : Rule of thumb for erasure coding parity & hot spares. `./erasure.py -n 16 -s 24000` → 10+4+2hs. Check out [the webUI](./erasure-calc/webUI.html)!
- [dhcp-client-annotator](./dhcp-client-annotator) : Annotate DHCP clients with human-readable names. Track devices coming/going. `./main.sh watch-diff`
- [ratphone](./ratphone) : unfinished project to make a computer that auto-reconnects to android debugger and exposes scrcpy
- [liver-sim](./liver-sim) : liver stress sim to get a feel for how bad terbinafine is. (tl;dr: tolerably bad if you're genetically predisposed, otherwise mild).

- [claude-remote-control-keepalive](./claude-remote-control-keepalive) : Keep Claude Code Remote Control switched on for chosen sessions, re-enabled from cron every 5 min. `./claude-remote-control-keepalive.sh enable my-session`
- [battery-discharge-logger](./battery-discharge-logger) : Don't spend a full discharge cycle gauging the health of your lead-acid batteries: take a few voltage readings in a web UI over 5–10 minutes and watch the health estimate's confidence grow with every data point. [Open it](https://vsharapov.github.io/vibe-collection/battery-discharge-logger/).
