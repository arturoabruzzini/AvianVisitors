# fugleramme on the homelab, WebP pages: implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move fugleramme off the bird Pi onto the Unraid homelab, leaving only BirdNET-Go on the Pi. Serve the kiosk, `/plain` and the phone/watch round tile as WebP.

**Architecture:** BirdNET-Go stays on the Pi (192.168.0.106:8090), and is reached over the LAN only for its small `/api/v2` JSON. fugleramme (fork `arturoabruzzini/fugleramme`, branch `round-render`) runs on the homelab, 192.168.0.50, as a Compose Manager project. The project uses the stock `uv` image with the fork's checkout mounted in, so it needs no Dockerfile. It serves on LAN port 8095, and on tailnet port 8443 through `tailscale serve`. The fork gains `/collage.webp` and `/round.webp` beside the PNG routes. The kiosk and `/plain` switch to WebP. The phone app fetches `/round.webp` from the homelab and still hands the watch a PNG.

**Tech stack:** Python 3.12 / Pillow (fork), Docker Compose on Unraid 6.18 with the compose.manager plugin, Tailscale serve, and Kotlin (`watch-os-faces` `:birdscore` / `:phone`).

**Spec:** no separate spec. The requirements are the user's message of 2026-12-10:
- move fugleramme to the homelab, with only BirdNET-Go on the Pi;
- switch the kiosk and `/plain` to WebP;
- switch the phone and watch tile to WebP if it is an easy code change, and otherwise keep a 1600 px PNG. It is easy: see Task 3;
- skip layout that fits the screen for now.

Rulings made without a spec are provisional.

## Global constraints

- Fork commits follow the fork's `AGENTS.md`: `type: description`, subject only, no AI trailers. Push to `origin round-render`.
- watch-os-faces: commit on main (no remote). AvianVisitors: commit and push on `avian-visitors`.
- The homelab port is **8095** on the LAN. Tailnet is **https://homelab.finch-justitia.ts.net:8443**. 443 is Unraid's own nginx: never touch it.
- The container's timezone is `Europe/London`, the same as the Pi's.
- Detector URL: `http://192.168.0.106:8090`.
- WebP encoding: `quality=85`, `method=4`. Keep the alpha channel for the round page.
- Keep `/collage.png` and `/round.png` working. Other clients and the tests rely on them.
- Never delete `~/fugleramme` on the Pi: BirdNET-Go's compose file and config live in `~/fugleramme/detector/`.
- The homelab runs Plex, Home Assistant and more. Never restart Docker, tailscaled or the array on it.

## Review focus

1. **Detector unreachable:** the Pi's Wi-Fi drops for minutes at a time. With the detector unreachable, `/collage.webp` and `/round.webp` must serve the last good page (same bytes, same ETag), not a 5xx, and must not hang past the client's timeout. The test is in Task 1.
2. **Clock and timezone:** "today" and the 12-hour round window come from the container's clock. A container in UTC would shift the window by an hour in summer. Checked in Task 2, Step 6.
3. **Old phone app after the cutover:** an uninstalled phone still asks `birdnet…/tile/birds-round.png`. That address will reach BirdNET-Go and get a non-image answer. The phone must keep its cached image: `interpret` throws on any non-image body. The test is in Task 3.
4. **Stale ETag:** the new app's first request carries the Pi's old ETag to the homelab. It must get a 200 with the image, never a 304 that leaves a PNG in the store under a WebP ETag. Different bytes give a different md5, so this holds; Task 3 asserts it on the device.
5. **Restarts:** after an Unraid reboot or a container restart, fugleramme must come back without network access to PyPI. `uv run --frozen` reuses the `/venv` volume. Checked in Task 2, Step 7.

---

### Task 1: WebP routes in the fork

**Files:**
- Modify: `src/fugleramme/modes.py` (`png_bytes`, `round_png_bytes`, their caches)
- Modify: `src/fugleramme/web/server.py` (`_page_png`, `_round_png`, the route table at about line 641)
- Modify: `src/fugleramme/web/static/kiosk.html` (`collage.png` → `collage.webp`, at lines 85 and 192)
- Modify: `src/fugleramme/web/static/plain.html` (`url(collage.png)` → `url(collage.webp)`)
- Test: `tests/test_server.py`, `tests/test_modes.py`

**Interfaces:**
- Produces: `modes.Format = Literal["png", "webp"]`.
- Produces: `modes.page_bytes(ctx: Context, fmt: Format) -> bytes` renders once per `state_key` and encodes each format at most once per key. `png_bytes(ctx)` stays as `page_bytes(ctx, "png")`.
- Produces: `modes.round_bytes(ctx: Context, fmt: Format) -> bytes`, the same arrangement for the round page. `round_png_bytes(ctx)` stays as `round_bytes(ctx, "png")`.
- Produces the routes `GET /collage.webp` and `GET /round.webp`: `image/webp`, the same ETag/304 handling, open like the PNG routes.

- [ ] **Step 1: Write the failing tests** in `tests/test_server.py`, next to the existing `/collage.png` and `/round.png` tests, reusing their fixtures:
  - `test_the_collage_comes_as_webp`: the body starts with `b"RIFF"` and has `b"WEBP"` at bytes 8 to 12, the header is `image/webp`, and it decodes to the same size as `/collage.png`.
  - `test_the_round_page_comes_as_webp_with_its_transparency`: 1600×1600, mode `RGBA` after `Image.open`, corner pixel alpha 0.
  - `test_an_unchanged_webp_page_is_a_304`: a second request with `If-None-Match` set to the first ETag gets 304.
  - `test_the_webp_page_outlives_the_detector`: render once, stop the fake detector, request again. Expect 200 with identical bytes. Reuse the detector-down pattern from the `/collage.png` tests around line 535.
  - Add `/collage.webp` and `/round.webp` to the open-routes list at about line 569.
  - `test_png_and_webp_share_one_render` in `tests/test_modes.py`: patch `modes.render` with a counter, call `page_bytes(ctx, "png")` then `page_bytes(ctx, "webp")`, and assert the counter is 1.
- [ ] **Step 2: Run them.** `uv run pytest -q tests/test_server.py tests/test_modes.py -k "webp or share_one_render or open"`. Expected: the new tests fail (404, or no `page_bytes`).
- [ ] **Step 3: Implement.**
  - In `modes.py`, the cache becomes `(key, Image.Image, dict[Format, bytes])`. Encode PNG at `compress_level=4` as today, and WebP at `quality=85, method=4`. The round page encodes RGBA WebP; the square page converts to RGB first.
  - In `server.py`, generalise `_page_png` and `_round_png` to take `fmt`. The held last-good bytes become `dict[Format, bytes]`, so each format falls back to its own copy.
  - The setup screen and the `under_test` banded page encode in the requested format too.
  - Register the two routes, then edit the two static pages.
- [ ] **Step 4: Run the full checks.** `uv run pytest -q` (expected: every test passes, the 23 known skips aside), then `uv run ruff format --check`, `uv run ruff check` and `uv run mypy`. Expected: all clean.
- [ ] **Step 5: Measure.** Render a busy page with the fake detector (`uv run fugleramme-fake-detector`, and the frame on another port). Record the PNG and WebP sizes of both routes in the ledger. Expected: WebP is at least 5 times smaller for `/collage`. Look at both WebPs over a dark background: no banding in the paper, clean feathered edges.
- [ ] **Step 6: Commit and push.**
  ```bash
  git commit -am "feat: serve the kiosk and round pages as webp" && git push origin round-render
  ```

### Task 2: fugleramme on the homelab

**Files (on `root@192.168.0.50`, SSH with key):**
- Create: `/mnt/user/appdata/fugleramme/src`, a `git clone -b round-render https://github.com/arturoabruzzini/fugleramme.git` checkout.
- Create: `/mnt/user/appdata/fugleramme/data/settings.json`, copied from the Pi's `~/fugleramme/detector/data/settings.json`.
- Create: `/mnt/user/appdata/fugleramme/docker-compose.yml`.
- Register: a Compose Manager project `fugleramme`, done the way `reitti`'s is (read `/boot/config/plugins/compose.manager/projects/reitti/` and copy its layout).
- Copy into the repo: `AvianVisitors/docs/homelab-fugleramme/docker-compose.yml`.

**Interfaces:**
- Consumes: Task 1's `round-render` HEAD.
- Produces: `http://192.168.0.50:8095/{plain,collage.webp,round.webp,frame.png,health}` and the same paths at `https://homelab.finch-justitia.ts.net:8443`.

- [ ] **Step 1: Confirm the homelab can reach BirdNET-Go.** From the homelab: `curl -s -m 10 http://192.168.0.106:8090/api/v2/detections/recent | head -c 200`. Expected: JSON. If it is refused, BirdNET-Go is bound to localhost; fix its published port in `~/fugleramme/detector/docker-compose.yml` on the Pi, and ledger the ruling.
- [ ] **Step 2: Write the compose file:**
  ```yaml
  services:
    fugleramme:
      image: ghcr.io/astral-sh/uv:python3.12-bookworm-slim
      container_name: fugleramme
      restart: unless-stopped
      working_dir: /app
      environment:
        TZ: Europe/London
        UV_PROJECT_ENVIRONMENT: /venv
        UV_LINK_MODE: copy
      volumes:
        - ./src:/app
        - ./venv:/venv
        - ./data:/data
      ports:
        - "8095:8095"
      command: uv run --frozen --no-dev fugleramme-frame --port 8095 --detector http://192.168.0.106:8090 --config /data/settings.json
  ```
  Leave `auto_update` off in `settings.json`; updates go through `git pull` (see Task 5).
- [ ] **Step 3: Start it.** `docker compose up -d` in `/mnt/user/appdata/fugleramme`, then wait for `curl -sf localhost:8095/health`. Expected: `ok` within 3 minutes. The first `uv sync` downloads the wheels.
- [ ] **Step 4: Tailnet.** `tailscale serve --bg --https=8443 http://127.0.0.1:8095`. From the Mac: `curl -s -o /dev/null -w '%{http_code}' https://homelab.finch-justitia.ts.net:8443/plain`. Expected: 200.
- [ ] **Step 5: Speed and byos.**
  - From the Mac, time `http://192.168.0.50:8095/collage.webp` and `/round.webp`. Expected: each under 2 s cold, and under 0.5 s once cached.
  - From inside byos: `docker exec trmnl_byos_next node -e 'fetch("http://192.168.0.50:8095/plain").then(r=>console.log(r.status))'`. Expected: 200.
- [ ] **Step 6: Clock.** `docker exec fugleramme date` shows the same local time as the Pi's `date`. `/state`'s token changes within a minute of a new detection showing up in BirdNET-Go's API.
- [ ] **Step 7: Restart without the network.**
  1. Block PyPI and GitHub for the container: use a throwaway `docker network disconnect` on its network, or set `UV_OFFLINE=1` in a one-off `docker compose run`.
  2. Restart the container.
  3. Expected: `/health` is back within 60 s.

  Then restore the network. Confirm that `tailscale serve status` lists 8443. Confirm the tailscale plugin keeps its state on the flash drive (`/boot/config/plugins/tailscale/`): it must survive an Unraid reboot. Do not restart tailscaled to prove it; ledger what you found.
- [ ] **Step 8: Commit.** Copy the compose file into `AvianVisitors/docs/homelab-fugleramme/`, commit `[DOCS] homelab compose for fugleramme`, and push.

### Task 3: phone fetches WebP from the homelab

**Files (`/Users/arturo/dev/watch-os-faces`):**
- Modify: `birdscore/src/main/kotlin/dev/arturo/watchfaces/birds/core/BirdsHttp.kt`, where `PATH` is about line 25 and `interpret`/`isPng` about lines 52 to 73.
- Modify: `BIRDS_BASE_URL` in the birdscore build file (`grep -rn BIRDS_BASE_URL birdscore/build.gradle*`).
- Modify: `phone/src/main/kotlin/dev/arturo/watchfaces/phone/birds/WatchPush.kt` (`shrink`).
- Test: `birdscore/src/test/kotlin/dev/arturo/watchfaces/birds/core/BirdsHttpTest.kt`.

**Interfaces:**
- Produces: `BirdsHttp.PATH = "/round.webp"`, `BIRDS_BASE_URL = "https://homelab.finch-justitia.ts.net:8443"`.
- Produces: `BirdsHttp.isImage(bytes: ByteArray): Boolean`, true for the PNG signature or for `RIFF????WEBP`. `interpret` throws `IOException("not an image (N bytes)")` otherwise.
- Keeps: `FetchResult.Updated.png` keeps its name. The store keeps its file names. Both now hold WebP; the Android decoders read either.

- [ ] **Step 1: Write the failing tests** in `BirdsHttpTest`:
  - `webpIsAnImage`: the 12-byte header `RIFF\0\0\0\0WEBP` plus one byte → true.
  - `htmlIsNotAnImage`: `"<!doctype html>"` → false. This is BirdNET-Go's page, which an uninstalled phone will now get from the Pi.
  - `interpretAcceptsWebp`: `interpret(200, { webp }, "\"e\"", 0, 5)` is `Updated` with `renderedAtMillis == 5`.
  - `interpretRejectsHtml200`: `assertFailsWith<IOException>`.
- [ ] **Step 2: Run them.** `./gradlew -q :birdscore:testDebugUnitTest --tests '*BirdsHttpTest*'`. Expected: they fail to compile (no `isImage`).
- [ ] **Step 3: Implement.**
  - `isImage`, used by `interpret`, plus the new `PATH` and base URL.
  - In `WatchPush.shrink`, always decode and re-encode as a PNG of `WATCH_PX`. Drop the "return the input when already small" shortcut, because the input may now be WebP and the watch is only ever handed PNG.
- [ ] **Step 4: Run the checks.**
  - `./gradlew -q :birdscore:testDebugUnitTest --tests '*BirdsHttpTest*' --tests '*BirdsStoreTest.markCurrent*' --tests '*FreshnessTest*'`. Expected: pass.
  - `./gradlew -q :phone:assembleDebug :watch:compileDebugKotlin`. Expected: success. `concurrentSavesNeverLoseTheImage` is a known failure that was already there. Ledger it; don't fix it here.
- [ ] **Step 5: Commit** on main: `Birds: fetch the round page as WebP from the homelab`.
- [ ] **Step 6: Hand off.** The user installs the phone app the way they usually do; the watch app is unchanged. Then check on the device:
  - The widget and tile update. This is the stale-ETag case: the first fetch must be a 200.
  - `adb logcat -s BirdsWidgetWorker` shows `updated:` once, then `not modified`.

### Task 4: retire fugleramme on the Pi

Start this task only after the user confirms both of these, because each cut-over blanks a client until it happens:
- the byos recipe URL is `http://192.168.0.50:8095/plain`;
- the phone app is installed.

**Files (on the Pi):**
- `/usr/local/bin/birdnet-health`: drop the frame `/health` check. Back it up as `.bak4`.
- The `fugleramme-frame` and `caddy` units: stop and disable them.
- Tailscale serve: `:443 → http://127.0.0.1:8090` (BirdNET-Go), and keep `:8443 → 8090`.

- [ ] **Step 1: Stop and disable.** `sudo systemctl disable --now fugleramme-frame caddy`. Expected: both `inactive`, and the `birdnet-go` container still `running`.
- [ ] **Step 2: Tailscale serve.** `sudo tailscale serve --bg --https=443 http://127.0.0.1:8090`. Expected: `tailscale serve status` lists 443 and 8443, both pointing at 8090.
- [ ] **Step 3: Watchdog.** Remove the `frame=` probe and its log field, and run it once by hand. Expected: a log line with `throttled= temp= wifi_dbm= mic=ok detector=running`.
- [ ] **Step 4: Check from the Mac.**
  - `https://birdnet.finch-justitia.ts.net/` → BirdNET-Go (302 or 200).
  - `https://birdnet.finch-justitia.ts.net/tile/birds-round.png` → not an image. This is what an old phone app sees; Task 3's tests pin that it keeps its cache.
  - `https://homelab.finch-justitia.ts.net:8443/round.webp` → 200 `image/webp`.

### Task 5: docs and memory

- [ ] **Step 1: Update `AvianVisitors/README.md`.** Point the retirement note at the homelab (`docs/homelab-fugleramme/`). Add the update steps:
  1. `cd /mnt/user/appdata/fugleramme/src && git pull`
  2. `cd .. && docker compose restart`
- [ ] **Step 2: Update memory.**
  - `birdnet-pi-host.md`: the Pi runs only BirdNET-Go. Tailnet 443 and 8443 both go to BirdNET-Go. Caddy and fugleramme-frame are disabled. Keep `~/fugleramme/detector`.
  - New memory `fugleramme-on-homelab.md`: compose path, ports 8095 and 8443, why not 443, the update steps, settings path. Add one line to `MEMORY.md`.
- [ ] **Step 3: Commit and push.** On `avian-visitors`: `[DOCS] fugleramme now runs on the homelab`, then push.
