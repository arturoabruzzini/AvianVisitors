# BirdNET-Pi + AvianVisitors → BirdNET-Go + Fugleramme Migration Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace BirdNET-Pi and AvianVisitors on the bird Pi with BirdNET-Go (detection) and fugleramme (collage), keeping the Inky Frame, the web page, the Wear OS tile and the phone widget working.

**Architecture:** On the same Pi 4, BirdNET-Go runs in Docker on `:8090` and fugleramme runs as a systemd service on `:8080`, both brought up by fugleramme's installer. Caddy stays as the front door on `:80`, so the tailnet URL `https://birdnet.finch-justitia.ts.net` and the tile path `/tile/birds-round.png` don't change. Fugleramme cannot draw a round, transparent collage. A small fork adds `/round.png`, and Caddy maps the tile path onto it. The Inky Frame keeps getting its image from byos_next. Only the bird-collage recipe's base URL changes, to fugleramme's `/plain` page.

**Tech Stack:** Python 3 + uv + Pillow + numpy (fugleramme), pytest, Docker (BirdNET-Go), Caddy, Tailscale serve, systemd, bash.

**Spec:** None written. The decisions come from the evaluation conversation of 2026-12-06 and are listed under Global Constraints.

## Global Constraints

- Pi: Raspberry Pi 4 Model B (3.7 GiB RAM), Debian 13 trixie aarch64, user `arturo`, passwordless sudo. Reach it over the tailnet: `ssh -o HostKeyAlias=birdnet.local arturo@birdnet.finch-justitia.ts.net`. On 2026-12-06 the LAN IP 192.168.0.106 timed out.
- Mic: USB `CM383-80864` (ALSA card 1).
- No detection history is kept. `~/BirdSongs` (18 GB) and `~/BirdNET-Pi` (2.1 GB) are deleted. Root is 94% full (1.8 GB free) and must be cleared before anything is installed.
- Keep on the Pi: Tailscale and its `serve` config, the persistent journald config, the Wi-Fi power-save-off config, both NetworkManager Wi-Fi profiles, and `/usr/local/bin/birdnet-health`, which is adapted in Task 5.
- Ports: fugleramme `:8080`, BirdNET-Go `:8090`, Caddy `:80`. Tailscale serves https `:443` → Caddy `:80` (unchanged) and adds https `:8443` → BirdNET-Go `:8090`.
- The tile/widget contract is unchanged: `GET /tile/birds-round.png` returns a 1600×1600 RGBA PNG. Its background is transparent, every bird lies inside the inscribed circle, it carries an `ETag`, and it answers `If-None-Match` with `304`. The phone fetches it with `BirdsHttp.PATH = "/tile/birds-round.png"`. No change in `watch-os-faces`.
- Tile window: 12 hours (from the 2026-09-29 tile design), whatever the frame's own Lookback setting is.
- Fork: `github.com/arturoabruzzini/fugleramme`, branch `round-render`, based on the latest upstream release tag. Leave the frame's `auto_update` off (the default) and don't press Update in its admin: an update checks out an upstream tag and drops the fork.
- Inky Frame: Pimoroni Inky Frame 7.3", 800×480, 7-colour ACeP. It is driven by `~/dev/trmnlframe` from byos_next on the homelab, using the `bird-collage` browser recipe. byos_next can't resolve `.local` names.
- BirdNET-Go is licensed CC-BY-NC-SA: personal use only.

## Review Focus

1. **No birds in the window** (night, or a fresh install): `/round.png` must return a fully transparent 1600×1600 PNG, never an error, a paper-coloured square or a perch drawn on paper. Tested in Task 1.
2. **BirdNET-Go down or restarting**: `/round.png` must serve the last good render, as `/collage.png` already does, not a 5xx that the phone could store over a good image. Tested in Task 1.
3. **Mic unplugged and replugged**: BirdNET-Go must get audio back without anyone doing anything. Tested by hand in Task 5.
4. **Pi reboot with no RTC**: every service (Docker BirdNET-Go, fugleramme, Caddy, Tailscale) comes back on its own, and nothing renders before NTP sets the time. Checked in Task 6.
5. **Caddy path mapping**: `/tile/birds-round.png` must return `/round.png`'s bytes and pass `If-None-Match`/`ETag` through unchanged, so the phone's 304 path still works. Checked in Task 4.

---

### Task 1: Round, transparent render in a fugleramme fork

All of this task runs locally on the Mac, not on the Pi.

**Files:**
- Modify: `src/fugleramme/render/packing.py`: add `blocked` to `spiral`, `scored` and the `Packer` type
- Modify: `src/fugleramme/render/collage.py`: add a `round_` parameter to `render_collage`, passed down to the packer call
- Modify: `src/fugleramme/modes.py`: add `round_png_bytes`
- Modify: `src/fugleramme/web/server.py`: add a `/round.png` route
- Test: `tests/test_packing.py`, `tests/test_round.py` (new), `tests/test_server.py`

**Interfaces:**
- Produces: `packing.circle_outside(width: int, height: int, margin: float = 0.04) -> np.ndarray`, a boolean (height, width) array that is True outside the inscribed circle shrunk by `margin` × the short side.
- Produces: `spiral(..., anchor=None, *, blocked: np.ndarray | None = None)` and `scored(..., anchor=None, *, cost, blocked: np.ndarray | None = None)`. A True cell is never covered by any sprite's mask. `scored` max-pools `blocked` onto its K-cell grid with the same `_pool` it uses for sprites. Pooling can only over-block, which is safe.
- Produces: `render_collage(..., round_: bool = False) -> Image.Image`. When `round_` is True it returns an RGBA image that starts fully transparent (no `blank()` paper, no perch when there are no birds). Names are forced off and there is no key. The packer is wrapped with `functools.partial(pack, blocked=circle_outside(*pack_size))` at the pack resolution.
- Produces: `modes.round_png_bytes(ctx: Context) -> bytes`, a PNG of `render_collage(..., resolution=(1600, 1600), round_=True)`. It is cached the way `png_bytes` is, keyed on `("round",) + state_key(ctx)`.
- Produces: HTTP `GET /round.png` → `image/png` through `_send_cached`, so it has an ETag and answers 304. It uses the settings with `lookback_hours=12` and `web_lock=False`. When the detector is unavailable it serves the last good bytes, like `_page_png` does.

- [ ] **Step 1: Fork and branch**

```bash
gh repo fork arnegiacomo/fugleramme --clone=false
git clone git@github.com:arturoabruzzini/fugleramme.git ~/dev/fugleramme
cd ~/dev/fugleramme
git checkout -b round-render "$(git describe --tags --abbrev=0)"
uv sync
uv run pytest -q
```
Expected: the upstream suite passes before any change.

- [ ] **Step 2: Write the failing packing test** in `tests/test_packing.py`, parametrised over both layouts like the existing tests:

```python
@pytest.mark.parametrize("layout", list(packing.LAYOUTS))
def test_blocked_cells_are_never_covered(layout):
    blocked = packing.circle_outside(300, 300)
    placed = packing.layout_of(layout).pack(_sprites(12, seed=3), 300, 300, None, blocked=blocked)
    assert placed is not None
    for sprite, x, y in placed:
        h, w = sprite.mask.shape
        assert not (blocked[y : y + h, x : x + w] & sprite.mask).any()
```
Use the sprite helper the file already has. If its name isn't `_sprites`, use whatever it is called.

- [ ] **Step 3: Run it and confirm it fails**

Run: `uv run pytest tests/test_packing.py -k blocked -v`
Expected: FAIL with `AttributeError: ... circle_outside` or `unexpected keyword argument 'blocked'`

- [ ] **Step 4: Implement `circle_outside` and `blocked`** in `packing.py`. `spiral` starts `occ` as a copy of `blocked` and seeds `filled` from it with the same `np.cumsum` it already uses. `scored` ORs the pooled `blocked` into `board.occ` before the first placement. The default `None` keeps every existing caller unchanged.

- [ ] **Step 5: Run the packing tests**

Run: `uv run pytest tests/test_packing.py -v`
Expected: all PASS, the old ones included.

- [ ] **Step 6: Write the failing render tests** in `tests/test_round.py`:

```python
def test_round_page_is_transparent_outside_the_circle(entries):  # 8 real artwork entries
    img = render_collage(entries, (400, 400), round_=True)
    assert img.mode == "RGBA" and img.size == (400, 400)
    alpha = np.asarray(img)[:, :, 3]
    yy, xx = np.mgrid[0:400, 0:400]
    outside = np.hypot(xx - 199.5, yy - 199.5) > 200
    assert alpha[outside].max() == 0
    assert alpha.max() == 255  # birds were drawn

def test_round_page_with_no_birds_is_fully_transparent():
    img = render_collage([], (400, 400), round_=True)
    assert np.asarray(img)[:, :, 3].max() == 0
```
For the `entries` fixture, take 8 `(name, path)` pairs from the bundled artwork the same way `tests/test_golden.py` finds them.

- [ ] **Step 7: Run them and confirm they fail**

Run: `uv run pytest tests/test_round.py -v`
Expected: FAIL with `unexpected keyword argument 'round_'`

- [ ] **Step 8: Implement `round_` in `render_collage`**, as the Interfaces block describes. The halo ring that `paper.py` draws round each cut-out stays: it is part of the bird, as on AvianVisitors' dark grounds.

- [ ] **Step 9: Run the render tests**

Run: `uv run pytest tests/test_round.py tests/test_golden.py -v`
Expected: all PASS. The golden images haven't changed, because the default `round_=False` draws exactly as before.

- [ ] **Step 10: Write the failing server tests** in `tests/test_server.py`, using the existing `frame` and `stranded` fixtures and the request helper the file already uses:

```python
def test_round_png_is_a_square_transparent_png_with_an_etag(frame):
    body, headers = _get(frame, "/round.png")
    img = Image.open(io.BytesIO(body))
    assert headers["Content-Type"] == "image/png"
    assert img.size == (1600, 1600) and img.mode == "RGBA"
    assert img.getpixel((0, 0))[3] == 0
    assert _status(frame, "/round.png", {"If-None-Match": headers["ETag"]}) == 304

def test_round_png_keeps_the_last_render_while_the_detector_is_down(...):
    # Render once over a live fake, take the detector down, then ask again:
    # 200 with the same bytes, not 5xx.
```
For the second test, follow how the existing tests for `/collage.png` with the detector down are built (look for `degraded` / `stranded`), and copy their pattern.

- [ ] **Step 11: Run them and confirm they fail**

Run: `uv run pytest tests/test_server.py -k round -v`
Expected: FAIL with 404 for `/round.png`

- [ ] **Step 12: Implement `round_png_bytes` and the `/round.png` route**, as the Interfaces block describes. The route builds its context from `replace(store.get(), lookback_hours=12, web_lock=False)`. It keeps its own last-good bytes, the way `_page_png` keeps `last_page`.

- [ ] **Step 13: Run the full suite and lint**

Run: `uv run pytest -q && uv run ruff check . && uv run mypy src`
Expected: all pass, no lint errors.

- [ ] **Step 14: Look at it.** Run `uv run fugleramme-fake-detector` in one terminal and `uv run fugleramme-dev` in another. Save `http://localhost:8080/round.png` and look at it over a dark and a light background. Birds should sit inside the circle, with nothing cut off at the edge.

- [ ] **Step 15: Commit and push**

```bash
git add -A src tests
git commit -m "feat: /round.png, a round transparent collage for watch tiles and widgets"
git push -u origin round-render
```

---

### Task 2: Remove BirdNET-Pi from the Pi

**Files (Pi):**
- Run: `~/BirdNET-Pi/scripts/uninstall.sh`
- Delete: `~/BirdSongs`, `~/BirdNET-Pi`
- Disable: `birdnet-render.timer`, `php8.4-fpm`, `icecast2`, `web_terminal`

**Interfaces:**
- Produces: a Pi with the mic free, at least 18 GB free, and Caddy, Tailscale and `birdnet-health` still installed.

- [ ] **Step 1: Save what you might want back.** Copy `/etc/caddy/Caddyfile`, `/usr/local/bin/birdnet-health` and `/etc/systemd/system/birdnet-render.*` to `~/dev/AvianVisitors/docs/pi-backup-2026-12-06/` on the Mac with `scp`.

- [ ] **Step 2: Stop the render timer and its watchdog restarts**

```bash
sudo systemctl disable --now birdnet-render.timer birdnet-health.timer
```

- [ ] **Step 3: Run the uninstaller, then delete the data**

```bash
bash ~/BirdNET-Pi/scripts/uninstall.sh
sudo systemctl disable --now php8.4-fpm icecast2 web_terminal 2>/dev/null || true
rm -rf ~/BirdSongs ~/BirdNET-Pi
sudo systemctl daemon-reload
```

- [ ] **Step 4: Verify**

Run: `df -h / ; systemctl list-units --no-legend | grep -i -E 'birdnet_|livestream|chart_viewer|spectrogram' ; fuser -v /dev/snd/* 2>&1`
Expected: at least 18 GB free, no BirdNET-Pi units listed, nothing holding the sound device. `caddy` and `tailscaled` are still active (Caddy now returns errors for the old site; Task 4 replaces its config).

---

### Task 3: Install BirdNET-Go and the fugleramme fork

**Files (Pi):**
- Create: `~/fugleramme` (by the installer), then switch it to the fork branch
- Create: `~/fugleramme/frame.env`, `~/fugleramme/detector/.env` (by the installer)

**Interfaces:**
- Consumes: the `round-render` branch from Task 1, and a cleared Pi from Task 2.
- Produces: BirdNET-Go detecting from the CM383 on `127.0.0.1:8090`, and fugleramme serving `127.0.0.1:8080/`, `/plain`, `/collage.png` and `/round.png`.

- [ ] **Step 1: Run the installer.** Answers: BirdNET-Go **No** (so it brings BirdNET-Go up in Docker with fugleramme's stricter detection config), frame port `8080`, BirdNET-Go port `8090`, mic check yes, USB gadget mode no. Reboot when it asks.

```bash
curl -fsSL https://raw.githubusercontent.com/arnegiacomo/fugleramme/main/install.sh | bash
```

- [ ] **Step 2: Switch the checkout to the fork**

```bash
cd ~/fugleramme
git remote add fork https://github.com/arturoabruzzini/fugleramme.git
git fetch fork round-render
git checkout -B round-render fork/round-render
uv sync
sudo systemctl restart fugleramme-frame
```
Use the unit name the installer printed if it isn't `fugleramme-frame`.

- [ ] **Step 3: Set up BirdNET-Go.** In its dashboard (`http://127.0.0.1:8090` through an SSH tunnel, or through `:8443` once Task 4 is done), use the first-run wizard to add the sound card `CM383-80864` and set the location to the home position. Keep fugleramme's detection thresholds.

- [ ] **Step 4: Verify detections and renders**

Run: `curl -s localhost:8090/api/v2/detections/recent | head -c 400; curl -s -o /tmp/r.png -w '%{http_code} %{content_type}\n' localhost:8080/round.png; python3 -c "from PIL import Image; i=Image.open('/tmp/r.png'); print(i.size, i.mode)"`
Expected: recent detections listed once birds are calling (the live spectrogram in BirdNET-Go shows audio even before then), `200 image/png`, and `(1600, 1600) RGBA`.

---

### Task 4: Caddy and Tailscale front door

**Files (Pi):**
- Replace: `/etc/caddy/Caddyfile`
- Tailscale serve: add https `:8443` → `127.0.0.1:8090`

**Interfaces:**
- Consumes: `:8080` and `:8090` from Task 3.
- Produces: `https://birdnet.finch-justitia.ts.net/` → fugleramme kiosk, `/tile/birds-round.png` → fugleramme `/round.png`, and `https://birdnet.finch-justitia.ts.net:8443/` → BirdNET-Go.

- [ ] **Step 1: Write the Caddyfile**

```
:80 {
	encode zstd gzip
	handle /tile/birds-round.png {
		rewrite * /round.png
		reverse_proxy 127.0.0.1:8080
	}
	handle {
		reverse_proxy 127.0.0.1:8080
	}
}
```

- [ ] **Step 2: Reload and add the BirdNET-Go port**

```bash
sudo caddy validate --config /etc/caddy/Caddyfile && sudo systemctl reload caddy
sudo tailscale serve --bg --https=8443 http://127.0.0.1:8090
sudo tailscale serve status
```
Expected: both `:443 → 127.0.0.1:80` and `:8443 → 127.0.0.1:8090` listed.

- [ ] **Step 3: Verify from the Mac, through the tailnet, with the phone's exact request**

```bash
u=https://birdnet.finch-justitia.ts.net/tile/birds-round.png
e=$(curl -sI "$u" | awk -F': ' 'tolower($1)=="etag"{print $2}' | tr -d '\r')
curl -s -o /dev/null -w '%{http_code}\n' "$u"
curl -s -o /dev/null -w '%{http_code}\n' -H "If-None-Match: $e" "$u"
```
Expected: an ETag is present, `200`, then `304`. Open `https://birdnet.finch-justitia.ts.net/` in Chrome and check the fugleramme kiosk loads. Open `:8443` and check the BirdNET-Go dashboard loads.

- [ ] **Step 4: Tile and widget.** On the phone, trigger the Birds widget refresh, then open the watch tile. Both should show the new fugleramme birds within one refresh. There is no code change in `watch-os-faces`.

---

### Task 5: Adapt the `birdnet-health` watchdog

**Files (Pi):**
- Modify: `/usr/local/bin/birdnet-health` (back it up first as `birdnet-health.bak3`)

**Interfaces:**
- Consumes: the BirdNET-Go container from Task 3. Its name comes from `docker ps --format '{{.Names}}'`.
- Produces: a watchdog that still logs throttling, temperature, Wi-Fi dBm and mic presence, and still brings Wi-Fi back. It restarts the BirdNET-Go container when the mic comes back after having been missing.

- [ ] **Step 1: Edit the script.** Remove the WAV-age and `peak=` checks and the `systemctl restart birdnet_recording` calls; those files no longer exist. Keep the Wi-Fi `nmcli connection up` logic unchanged. Add: when `arecord -l` shows `CM383` and a state file `/run/birdnet-health.mic-missing` exists, run `docker restart <container>` and remove the file. When the mic is missing, create that file and log `mic=MISSING` as today.

- [ ] **Step 2: Re-enable it and test by unplugging the mic**

```bash
sudo systemctl enable --now birdnet-health.timer
```
Unplug the CM383, wait for one 5-minute run, plug it back in, and wait for the next run. This step needs the user at the Pi: ask them to do the unplug and the replug, and to say when each is done.
Expected: `journalctl -t birdnet-health` shows `mic=MISSING`, then a `docker restart`. BirdNET-Go's live spectrogram moves again.

---

### Task 6: Inky Frame through byos_next, a reboot test, and retiring AvianVisitors

**Files:**
- byos_next (UI only): set the `bird-collage` recipe's **BirdNET base URL** param to `http://<the host it uses today>/plain`
- fugleramme admin: Frame → **External e-ink panel** on, **External panel size** 7.3", **Lock to panel** on
- Modify: `~/dev/AvianVisitors/README.md`: add a note at the top that this Pi now runs fugleramme
- Modify: memory `birdnet-pi-host.md`: new services, ports, URLs and the watchdog change

**Interfaces:**
- Consumes: `/plain` through Caddy from Task 4.
- Produces: the Inky Frame showing the fugleramme collage at 800×480.

- [ ] **Step 1: Size the page to the frame.** In fugleramme's admin, turn on the external panel at 7.3" with Lock to panel, so `/collage.png` and `/plain` are 5:3, 800×480. The kiosk in a browser also becomes 5:3. That's accepted, because the frame is the main screen.

- [ ] **Step 2: Point the recipe at it.** In byos_next, change the `bird-collage` screen's base URL from the AvianVisitors root to `/plain` on the same host. Keep the host it uses today, because byos_next can't resolve `.local`. The `kiosk`, `hours`, `theme`, `w` and `h` query parameters the recipe appends are ignored by `/plain`.

- [ ] **Step 3: Verify.** Open the recipe's preview in byos_next: the collage should fill 800×480 with no letterboxing and no browser chrome. Then wake the Inky Frame (press a button) and check it draws the collage. Check that the colours dither acceptably on the 7-colour panel. If it looks muddy, try `/frame.png` (Spectra-6 pre-dithered) as the URL instead and keep whichever looks better.

- [ ] **Step 4: Reboot test**

```bash
sudo reboot
```
After about 3 minutes, check from the Mac: the kiosk loads, `/tile/birds-round.png` returns 200, the `:8443` dashboard loads, and `docker ps` shows BirdNET-Go up. Check the first render after boot carries the right time, not the stale clock from before NTP synced.

- [ ] **Step 5: Retire AvianVisitors and record the new setup.** Add the README note, update the `birdnet-pi-host` memory, then commit on `avian-visitors` and push. This includes the plan and `docs/pi-backup-2026-12-06/`.

```bash
cd ~/dev/AvianVisitors
git add README.md docs/
git commit -m "[DOCS] the Pi now runs BirdNET-Go + fugleramme; AvianVisitors retired"
git push
```

- [ ] **Step 6 (optional): Upstream the round render.** If the round render holds up for a week, open a PR from `arturoabruzzini/fugleramme:round-render` to `arnegiacomo/fugleramme`. Then the Pi can go back to upstream releases and auto-update.
