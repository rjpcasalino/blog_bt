---
title: 'We are higher than a MFer'
layout: post
---

**Forever Toons (Channel 99.1)**: a nonstop homenet TV station wired to every screen in the house.

It's all fun and games until you're a parent. The world looks differen after u watch [*The Exorcist*](https://www.youtube.com/watch?v=cqLiNIjq1oE) and remember that Satan is the ancient enemy of all people and God is Creator and War Secretary of All and and and machines will never replace us! Just a reminder: this is all about a local multimodal vision AI that watches every frame offline and burns a quiet, broadcast-style **Content Advisory** into the live feed whenever a cartoon depicts a gun, weapon, or instrument of violence.

*Don't you grow up in a hurry your mommy would be worried...*

<div style="text-align: center; margin: 1.5em 0;">
  <img class="zoomable" src="/static/imgs/forever-toons-webui.jpg" alt="Forever Toons CH 99.1 Web Console streaming The Flintstones live with 136 shorts, 37.8h archive, and Up Next schedule featuring Looney Tunes, Popeye, Tiny Toon Adventures, Rocko's Modern Life, and Challenge of the GoBots" style="max-width: 900px; width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
  <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em><code>toons.home.arpa</code> live on air with <strong>The Flintstones</strong> (MeTV Toons OTA) and <strong>Looney Tunes</strong>, <strong>Popeye</strong>, <strong>Tiny Toon Adventures</strong>, <strong>Rocko's Modern Life</strong>, and <strong>Challenge of the GoBots</strong> queued Up Next—complete with Weapon / Violence badges.</em></p>
</div>

## Starships were meant to fly reach out and touch the sky

No half-measures, no cloud subscriptions, no spinning wheels. The whole rig runs declaratively on [NixOS](https://nixos.org/) across three homelab machines working in tight formation:

- **`bufflehead.home.arpa`** (Intel Core i3-8109U, [Quick Sync VAAPI](https://en.wikipedia.org/wiki/Video_Acceleration_API)): The mothership. Holds the SQLite vault, runs the 24/7 [FFmpeg](https://ffmpeg.org/) broadcast engine, and serves raw [`/stream.ts` (MPEG-TS)](https://en.wikipedia.org/wiki/MPEG_transport_stream), [`/hls/live.m3u8` (HLS)](https://en.wikipedia.org/wiki/HTTP_Live_Streaming), and [`/epg.xml` (XMLTV)](https://wiki.xmltv.org/index.php/Main_Page).
- **`nintendo.home.arpa`** (Raspberry Pi 3B+ + Hauppauge WinTV-dualHD USB TV tuner running [Tvheadend](https://tvheadend.org/)): The antenna hookup, pulling **[MeTV Toons](https://en.wikipedia.org/wiki/MeTV_Toons) (44.7)** straight out of the Seattle sky via the United States [ATSC 1.0](https://en.wikipedia.org/wiki/ATSC_standards) digital TV broadcast standard.
- **`yang.home.arpa`** (Radeon GPU + [Ollama](https://ollama.com/) `gemma4:31b`): The quiet guardian on watch duty, inspecting every single cartoon offline so nothing sneaks onto the screen unannounced.

<div style="text-align: center; margin: 1.5em 0; overflow-x: auto;">
<svg viewBox="0 0 860 290" xmlns="http://www.w3.org/2000/svg" style="max-width: 860px; width: 100%; height: auto; background: #0e1019; border-radius: 10px; border: 1px solid #2b3248;">
  <defs>
    <marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#38c9b4"/>
    </marker>
    <marker id="arrg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#f5b841"/>
    </marker>
  </defs>
  <rect x="20" y="24" width="185" height="66" rx="8" fill="#182035" stroke="#38c9b4" stroke-width="1.5"/>
  <text x="112" y="50" text-anchor="middle" fill="#f5b841" font-family="sans-serif" font-size="13" font-weight="bold">Optical Disc Rips (zits)</text>
  <text x="112" y="70" text-anchor="middle" fill="#dce2f2" font-family="sans-serif" font-size="11">Looney Tunes Blu-ray + DVD</text>
  <rect x="20" y="112" width="185" height="66" rx="8" fill="#182035" stroke="#38c9b4" stroke-width="1.5"/>
  <text x="112" y="138" text-anchor="middle" fill="#f5b841" font-family="sans-serif" font-size="13" font-weight="bold">OTA Tuner (nintendo)</text>
  <text x="112" y="158" text-anchor="middle" fill="#dce2f2" font-family="sans-serif" font-size="11">MeTV Toons 44.7 SNR-Gated DVR</text>
  <rect x="20" y="200" width="185" height="66" rx="8" fill="#182035" stroke="#e84a5f" stroke-width="1.5"/>
  <text x="112" y="226" text-anchor="middle" fill="#ffd166" font-family="sans-serif" font-size="13" font-weight="bold">Local Vision AI (yang)</text>
  <text x="112" y="246" text-anchor="middle" fill="#dce2f2" font-family="sans-serif" font-size="11">gemma4:31b 2-Stage Scanner</text>
  <rect x="280" y="58" width="250" height="174" rx="10" fill="#141a2b" stroke="#f5b841" stroke-width="2"/>
  <text x="405" y="88" text-anchor="middle" fill="#f5b841" font-family="sans-serif" font-size="15" font-weight="bold">bufflehead :8097</text>
  <text x="405" y="112" text-anchor="middle" fill="#38c9b4" font-family="sans-serif" font-size="12" font-weight="bold">Forever Toons Engine (CH 99.1)</text>
  <text x="405" y="136" text-anchor="middle" fill="#dce2f2" font-family="sans-serif" font-size="11">SQLite Vault (BLURAY &gt; DVD &gt; OTA)</text>
  <text x="405" y="156" text-anchor="middle" fill="#dce2f2" font-family="sans-serif" font-size="11">Intel VAAPI h264 + bwdif Deinterlace</text>
  <text x="405" y="176" text-anchor="middle" fill="#dce2f2" font-family="sans-serif" font-size="11">12s Broadcast Content Advisory Bug</text>
  <text x="405" y="198" text-anchor="middle" fill="#9ba5bf" font-family="sans-serif" font-size="10">/stream.ts • /hls/live.m3u8 • /epg.xml</text>
  <rect x="610" y="24" width="230" height="52" rx="8" fill="#182035" stroke="#f5b841" stroke-width="1.5"/>
  <text x="725" y="47" text-anchor="middle" fill="#ffffff" font-family="sans-serif" font-size="12" font-weight="bold">Fire TV Omni (Homenet TV)</text>
  <text x="725" y="64" text-anchor="middle" fill="#9ba5bf" font-family="sans-serif" font-size="10">Direct /stream.ts via libVLC (~508 ms)</text>
  <rect x="610" y="90" width="230" height="52" rx="8" fill="#182035" stroke="#38c9b4" stroke-width="1.5"/>
  <text x="725" y="113" text-anchor="middle" fill="#ffffff" font-family="sans-serif" font-size="12" font-weight="bold">Samsung Q60T (Tizen 5.5)</text>
  <text x="725" y="130" text-anchor="middle" fill="#9ba5bf" font-family="sans-serif" font-size="10">Native AVPlay App (ToonsApp01)</text>
  <rect x="610" y="156" width="230" height="52" rx="8" fill="#182035" stroke="#38c9b4" stroke-width="1.5"/>
  <text x="725" y="179" text-anchor="middle" fill="#ffffff" font-family="sans-serif" font-size="12" font-weight="bold">Porthole 7&quot; Pi 4B Kiosk</text>
  <text x="725" y="196" text-anchor="middle" fill="#9ba5bf" font-family="sans-serif" font-size="10">Native mpv + Live Lua OSD</text>
  <rect x="610" y="222" width="230" height="46" rx="8" fill="#182035" stroke="#38c9b4" stroke-width="1.5"/>
  <text x="725" y="243" text-anchor="middle" fill="#ffffff" font-family="sans-serif" font-size="12" font-weight="bold">Web Console (toons.home.arpa)</text>
  <text x="725" y="259" text-anchor="middle" fill="#9ba5bf" font-family="sans-serif" font-size="10">HLS.js + Vault Inspector + Overrides</text>
  <line x1="205" y1="57" x2="278" y2="108" stroke="#38c9b4" stroke-width="2" marker-end="url(#arr)"/>
  <line x1="205" y1="145" x2="278" y2="145" stroke="#38c9b4" stroke-width="2" marker-end="url(#arr)"/>
  <line x1="205" y1="233" x2="278" y2="188" stroke="#f5b841" stroke-width="2" marker-end="url(#arrg)"/>
  <line x1="530" y1="100" x2="608" y2="50" stroke="#f5b841" stroke-width="2" marker-end="url(#arrg)"/>
  <line x1="530" y1="130" x2="608" y2="116" stroke="#38c9b4" stroke-width="2" marker-end="url(#arr)"/>
  <line x1="530" y1="162" x2="608" y2="182" stroke="#38c9b4" stroke-width="2" marker-end="url(#arr)"/>
  <line x1="530" y1="192" x2="608" y2="244" stroke="#38c9b4" stroke-width="2" marker-end="url(#arr)"/>
</svg>
<p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>No floor, no ceiling: optical discs, Seattle ATSC airwaves, and local vision AI all dropping straight into Channel 99.1.</em></p>
</div>

Why **Channel 99.1**? Because local Seattle OTA runs `4.1` through `56.x` and my curated Internet TV lineup starts at `202`. In the US [ATSC](https://en.wikipedia.org/wiki/ATSC_standards) broadcast system, stations split a single RF transmitter into numbered [virtual subchannels](https://en.wikipedia.org/wiki/Virtual_channel) (like `4.1`, `5.1`, or `44.7`). Channel `99.1` sits right in the VIP section between local broadcast and Internet TV with a crisp `.1` subchannel—no collisions, instant flex.

## Pop the Discs In: Building a Self-Upgrading Vault

I'm on the floor, floor I love to dance. Stack of **Looney Tunes** Blu-rays and Golden Collection DVDs, **Tiny Toon Adventures**, **Rocko's Modern Life**, straight through the ASUS BW-16D1HT on `zits` into a vault that literally upgrades itself while you sleep:

- **Zero duplicate playlists**: Animation box sets love sneaking a giant "Play All" title right next to individual shorts sharing the exact same `.m2ts` segments. We inspect [MakeMKV](https://www.makemkv.com/)'s segment maps (`segs`) up front and drop the clutter before a single megabyte hits `bufflehead`.
- **Verified to the last byte**: Every MKV runs through `ffmpeg -v error -i file.mkv -c copy -f null -` on NVMe before `rsync`. No corrupt frames allowed at this party.
- **Automatic VIP upgrades (`BLURAY &gt; DVD &gt; OTA`)**: Catch a cartoon off **MeTV Toons (44.7)** tonight, rip the 1080p Blu-ray next week, and the vault automatically marks the OTA copy `superseded=1` and crowns the Blu-ray master—keeping play counts and favorites intact.

<div style="text-align: center; margin: 1.5em 0;">
  <img class="zoomable" src="/static/imgs/forever-toons-vault-rocko.jpg" alt="Forever Toons Vault browser filtered to Rocko's Modern Life Blu-ray rips with BLURAY source badges and Weapon/Violence pills" style="max-width: 900px; width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
  <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>Inside the Vault browser: <strong>Rocko's Modern Life</strong> Blu-ray rips sitting cleanly beside DVD and OTA captures (<code>Blu-ray: 32 | DVD: 86 | OTA: 18</code>).</em></p>
</div>

And because Channel `99.1` doesn't discriminate between golden-age Warner Bros. slapstick and hand-animated 1990s mecha peak, the 4-episode OVA edition of **[Macross Plus](https://en.wikipedia.org/wiki/Macross_Plus) (1994)**—Shoji Kawamori and Shinichiro Watanabe's masterpiece with Yoko Kanno's soundtrack and Ichiro Itano's [Itano Circus](https://en.wikipedia.org/wiki/Ichiro_Itano) missile swarms—moved straight into the rotation alongside **Robotech**, **Jonny Quest**, and the **Dragon Ball Z** theatrical features (pushing the vault to **241 active titles / 87.1 hours / 442 GB**):

<div style="text-align: center; margin: 1.5em 0;">
  <img class="zoomable" src="/static/imgs/forever-toons-macross-vault.jpg" alt="Forever Toons CH 99.1 streaming Macross Plus (1994) Episode 1 live with AC3 5.1 Surround and local Vision AI proof thumbnails catching rocket exhaust at 02:10 and mecha laser beams at 02:34" style="max-width: 900px; width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
  <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em><strong>Macross Plus (1994)</strong> live on Channel 99.1: <code>gemma4:31b</code> didn't blink at 1990s anime either—flagging Episode 1 with 95% confidence for a rocket in flight at <code>02:10</code> and mecha laser fire at <code>02:34</code>.</em></p>
</div>

<div style="display: flex; flex-wrap: wrap; gap: 16px; justify-content: center; margin: 1.5em 0;">
  <div style="flex: 1 1 320px; max-width: 48%; text-align: center;">
    <img class="zoomable" src="/static/imgs/forever-toons-macross-yf21.jpg" alt="Deinterlaced frame from Macross Plus Episode 4 showing Guld Goa Bowman's YF-21 unleashing an Itano Circus micro-missile barrage" style="width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>Forced <code>bwdif</code> deinterlacing paying off on 1994 NTSC animation: Guld Goa Bowman's brain-controlled <strong>YF-21</strong> unleashing a full Itano Circus micro-missile swarm in Episode 4.</em></p>
  </div>
  <div style="flex: 1 1 320px; max-width: 48%; text-align: center;">
    <img class="zoomable" src="/static/imgs/forever-toons-macross-ghost-hud.jpg" alt="Deinterlaced frame from Macross Plus Episode 4 showing the YF-21 LIMITARE POINT DANGER HUD lock during Guld's final sacrifice against the unmanned Ghost X-9" style="width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>Machines will never replace us: Guld tearing the limiters off the YF-21 (<code>LIMITARE POINT DANGER</code>) in his final high-G dogfight sacrifice against Sharon Apple's unmanned <strong>Ghost X-9</strong>.</em></p>
  </div>
</div>


## Catching Airwaves Without Catching "DTV Snow"

Seattle broadcasts **[MeTV Toons](https://en.wikipedia.org/wiki/MeTV_Toons)** free over the air on subchannel **44.7**—*Popeye*, *Tom &amp; Jerry*, *Speed Racer*, *Woody Woodpecker*, *The Real Ghostbusters*, *The Flintstones*. Unlike old analog NTSC television, US [ATSC digital TV](https://en.wikipedia.org/wiki/ATSC_standards) suffers from the digital **[cliff effect](https://en.wikipedia.org/wiki/Cliff_effect)**: instead of gentle analog snow, weak reception turns into "DTV snow" (frozen green macroblocks and shrieking [AC-3](https://en.wikipedia.org/wiki/Dolby_Digital) audio dropouts). Not on my channel.

So the unattended DVR on `bufflehead` got two strict house rules:
1. **SNR gate before record**: Checks live tuner [signal-to-noise ratio (SNR)](https://en.wikipedia.org/wiki/Signal-to-noise_ratio) on `nintendo` first. Weak signal? Skip it—we only want crisp captures in the vault.
2. **Ad trim + decode check**: Trims broadcast commercials cleanly and counts `ffmpeg` decode errors. When a *Flintstones* recording came back with 47 video and 9 audio glitches, it got bounced straight to quarantine.

<div style="text-align: center; margin: 1.5em 0;">
  <img class="zoomable" src="/static/imgs/forever-toons-metv-dvr.jpg" alt="Forever Toons MeTV DVR console showing Smart Auto-Record Watchers and 72-hour MeTV Toons Guide recording The Real Ghostbusters with TMNT, Sonic, and Underdog auto-queued" style="max-width: 900px; width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
  <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>The live <strong>MeTV DVR</strong> tab: Smart Auto-Record watchers tracking <strong>Tom &amp; Jerry</strong>, <strong>Popeye</strong>, <strong>Woody Woodpecker</strong>, and <strong>The Flintstones</strong> while <strong>The Real Ghostbusters</strong> records live and <strong>TMNT</strong>, <strong>Sonic</strong>, and <strong>Underdog</strong> sit auto-queued.</em></p>
</div>

## Keeping Score on Disk: Power-User DVR &amp; Read-Only Vault Guardrails

Leaving an automated ATSC DVR running 24/7 for a week exposed the quiet way unattended media servers eat themselves: 42 signal-rejected MPEG-2 captures (`24.3 GB`) sitting invisibly inside `.rejected/`, 11 interrupted `.incoming/*.ts` orphan streams (`6.0 GB`) left behind after service restarts, and zero UI guardrails distinguishing an expendable Tuesday-morning OTA capture from a pristine Blu-ray rip.

So **Forever Toons** grew a dedicated **`Storage` tab** and power-user DVR lifecycle engine built around one ironclad rule—**physical Blu-ray and DVD rips are strictly read-only (`RO`)**:

- **Stacked OTA Budget &amp; Runway Telemetry**: Tracks `/mnt/mybook` free space (`11.65 TB` free of `16 TB`) alongside a dedicated `100 GB` OTA soft quota broken down across live Vault recordings, `.rejected/` quarantine, and `.incoming/` partials—complete with 7-day growth rate, runway days remaining, and one-click reclaimable space.
- **Startup Orphan Recovery &amp; Vault-Aware Deduplication**: Any recording interrupted mid-airing by a reboot automatically reconciles on boot for 1-click rescue, smart watchers check `vault.db` before scheduling so we don't re-record episodes we already own on disc, and back-to-back recordings automatically trim overlapping `-60s / +90s` padding instead of fighting over a tuner.
- **Recorded OTA Manager &amp; Dry-Run Retention**: Pin keepers forever (`keep_forever=1`), re-run commercial trimming, shrink bulky ATSC MPEG-2 captures down to hardware Intel `iHD` VAAPI H.264 in the background, and preview every retention rule via **`Preview Cleanup (Dry-Run)`** before a single byte is unlinked. Any `DELETE` or `shrink` call targeting a Blu-ray or DVD path outside `OTA/` gets bounced at the API boundary with `HTTP 403`.

<div style="display: flex; flex-wrap: wrap; gap: 16px; justify-content: center; margin: 1.5em 0;">
  <div style="flex: 1 1 320px; max-width: 48%; text-align: center;">
    <img class="zoomable" src="/static/imgs/forever-toons-storage-budget.jpg" alt="Forever Toons Storage tab exposing 31.13 GB of reclaimable .rejected quarantine and .incoming orphan files on the stacked 100 GB OTA budget bar alongside the Recorded OTA Manager" style="width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>Catching silent space leaks red-handed: the new <strong>Storage</strong> tab exposing <code>24.27 GB</code> in <code>.rejected</code> quarantine and <code>5.98 GB</code> in <code>.incoming</code> orphans (<code>31.13 GB</code> reclaimable) alongside per-recording Pin, Re-Trim, and VAAPI H.264 Shrink controls.</em></p>
  </div>
  <div style="flex: 1 1 320px; max-width: 48%; text-align: center;">
    <img class="zoomable" src="/static/imgs/forever-toons-storage-series.jpg" alt="Forever Toons Storage tab showing Macross Plus cockpit frame live on air alongside the Vault Footprint by Series breakdown with RO read-only badges on Robotech, Jonny Quest, Rocko's Modern Life, Tiny Toon Adventures, Dragon Ball Z, and Macross Plus" style="width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>After cleanup (<code>442.0 GB / 87.1h / 241 titles</code>): <strong>Macross Plus</strong> cockpit animation live on air next to the per-series footprint table—with strict <code>RO</code> read-only locks protecting Blu-ray and DVD rips from DVR retention sweeps.</em></p>
  </div>
</div>

## ACME Rocket: Zero Combing, Zero Buffering

Mixing 1080p Blu-rays, [480i interlaced](https://en.wikipedia.org/wiki/Interlaced_video) US [NTSC](https://en.wikipedia.org/wiki/NTSC) DVDs, and ATSC broadcasts into one nonstop 24/7 stream taught us three real-world lessons fast:

- **Kill the combing lines**: [`bwdif=mode=0:parity=-1:deint=1`](https://ffmpeg.org/ffmpeg-filters.html#bwdif) only deinterlaces frames that politely flag themselves interlaced—and 2000s cartoon DVDs (especially hard-[telecined](https://en.wikipedia.org/wiki/Telecine) discs) lie constantly. Forcing `bwdif=mode=0:parity=-1:deint=0` on SD sources (`&lt;=576p`) before scaling to `720p30` on Intel [VAAPI](https://en.wikipedia.org/wiki/Video_Acceleration_API) turned blurry interlaced lines into razor-sharp cels overnight.
- **Ditch browser HLS overhead**: Running [`hls.js`](https://github.com/video-dev/hls.js/) inside Chromium on a Pi 4B touchscreen kiosk (`porthole`) was chewing CPU and wearing out flash storage. Pointing `porthole-tv` ([`mpv`](https://mpv.io/)) and my Fire TV **Homenet TV** app ([`libVLC`](https://www.videolan.org/vlc/libvlc.html)) directly at **`/stream.ts`** dropped Fire TV tune latency to **508 milliseconds**—basically instant.
- **No more audio crunch on transitions**: Locking the Quick Sync VAAPI encoder (`h264_vaapi`, 1-second [GOPs](https://en.wikipedia.org/wiki/Group_of_pictures), clean audio normalization) kept transitions smooth whether jumping from a 1946 mono Looney Tunes short straight into 1995 stereo *Rocko's Modern Life*.

## *Violent Crimes* Talking sleeping knowing you wanna cry all night

Here's the part where the club lights dim and the piano chords from Ye's [*Violent Crimes*](https://en.wikipedia.org/wiki/Violent_Crimes_(song)) come in—right alongside Nicki Minaj's dead-serious voice note reminding you that the world is wild and you don't realize how savage things look until you're the one protecting a little kid on the couch.

When you were ten, you didn't think twice about Elmer Fudd shoving a double-barrel shotgun down a rabbit hole, Yosemite Sam unloading six-shooters in every direction, Bugs Bunny calmly pulling a revolver out of his tuxedo, or Wile E. Coyote lighting six-foot bundles of ACME dynamite. It was all part of the story. Then you become a parent, and overnight your whole lens flips. You don't want to erase the art or lock classic animation in a vault—you want her to remember the light—but you *do* want a heads-up before the cartoon violence hits the screen.

Episode synopses lie by omission. *Rhapsody Rabbit*'s description only mentions Bugs playing Franz Liszt on a grand piano—it says nothing about timestamp `01:14`, when Bugs pulls a revolver out of his jacket and shoots a coughing heckler in the crowd. Nobody has time to hand-audit 35+ hours of animation frame by frame.

So we put **`gemma4:31b`** on watch duty offline (`yang.home.arpa:11434`) with a **two-stage local vision scanner** (`forever-toons-scan-advisories`):

1. **Stage 1 (High-Recall Triage)**: Samples 1 frame every 4 seconds into 3&times;3 contact sheets (9 frames per call) and flags any cell showing firearms, explosives (dynamite, bombs, rockets, TNT), blades, mallets/clubs, or improvised instruments of violence.
2. **Stage 2 (Strict Full-Res Verification)**: Pulls the full-res frame for each candidate, rejects benign lookalikes (telescopes, carrots, umbrellas, musical instruments), requires `&gt;= 0.85` confidence, and saves up to 3 JPEG proof frames + timestamps straight into SQLite (`vault.db`).

<div style="display: flex; flex-wrap: wrap; gap: 16px; justify-content: center; margin: 1.5em 0;">
  <div style="flex: 1 1 320px; max-width: 48%; text-align: center;">
    <img class="zoomable" src="/static/imgs/forever-toons-rhapsody-proof.jpg" alt="Vision AI proof frame from Rhapsody Rabbit at 01:14 showing Bugs Bunny pointing a revolver" style="width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>Seeing what the synopsis hid: <code>gemma4:31b</code> catching Bugs Bunny's revolver in <strong>Rhapsody Rabbit</strong> at 01:14.</em></p>
  </div>
  <div style="flex: 1 1 320px; max-width: 48%; text-align: center;">
    <img class="zoomable" src="/static/imgs/forever-toons-broadcast-bug.jpg" alt="Live Forever Toons broadcast frame showing top-left 12-second Content Advisory overlay" style="width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>A quiet 12-second top-left broadcast advisory bug burned right into the live <code>ffmpeg</code> stream—works on every TV automatically. This said 'gunplay' when the model was originally asked to find moments of whatever 'gunplay' is. </em></p>
  </div>
</div>

Calibration on a 10-cartoon golden set—including *What's Opera, Doc?* (Elmer Fudd in Viking armor, zero weapons) and *Rhapsody Rabbit*—scored a clean **10/10**. When we broadened the scope beyond firearms to **Gun / Weapon / Instrument of Violence**, `gemma4:31b` started catching cannons in *Mouse Wreckers*, lit rockets in *Bad Ol' Putty Tat*, giant chef mallets in *French Rarebit*, and Road Runner classics like *Ready, Set, Zoom!* and *Zoom and Bored*—100% local, zero cloud APIs.

<pre><code>forever-toons-scan-advisories --rescan --only-clean --early-exit 1 --min-conf 0.85</code></pre>

Every flagged short automatically gets:

- A **12-second top-left broadcast advisory bug** burned straight into the live video stream (`CONTENT ADVISORY / GUN / WEAPON / INSTRUMENT OF VIOLENCE`).
- Crisp **`⚠ WEAPON / VIOLENCE`** pills across the Web UI, Fire TV, Samsung Tizen, and `porthole-tv`.
- Clickable **proof thumbnails** and one-click manual overrides (`Flag` / `Clear` / `Reset Auto`) right inside the Vault inspector.

When the scope was broadened to include not only guns, but also weapons and whatever "instrument of violence" means to the model, we noticed that confidence remained high—even though cigars and golf clubs are definitely not dynamite sticks. Nevertheless, the results are great, and the scanner can (and will) be improved.

<div style="display: flex; flex-wrap: wrap; gap: 16px; justify-content: center; margin: 1.5em 0;">
  <div style="flex: 1 1 320px; max-width: 48%; text-align: center;">
    <img class="zoomable" src="/static/imgs/forever-toons-inspector-rocko.jpg" alt="Forever Toons Vault Advisory Inspector showing Rocko's Modern Life Hair Licked / Gutter Balls false-positive cigar flagged as dynamite at 01:38 with one-click override buttons" style="width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>Vault Inspector on <strong>Rocko's Modern Life</strong> (<em>Hair Licked</em>): <code>gemma4:31b</code> swearing with 98% confidence that a cigar at <code>01:38</code> is a stick of dynamite—which is exactly why one-click overrides exist.</em></p>
  </div>
  <div style="flex: 1 1 320px; max-width: 48%; text-align: center;">
    <img class="zoomable" src="/static/imgs/forever-toons-inspector-mouse.jpg" alt="Forever Toons Vault Advisory Inspector showing Looney Tunes Mouse Wreckers flagged at 03:10 with cannon proof thumbnail and override buttons" style="width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>Vault Inspector on <strong>Looney Tunes</strong> (<em>Mouse Wreckers</em>): catching what it 'sees' as a firing cannon at <code>03:10</code> under the expanded Weapon / Violence rubric.</em> Close but no cannon</p>
  </div>
</div>

## Every Screen in the House

Because Channel `99.1` speaks plain broadcast standards (`/stream.ts`, `/hls/live.m3u8`, `/epg.xml`, `/api/status`), every TV and kiosk in the house tunes right in:

<div style="display: flex; flex-wrap: wrap; gap: 16px; justify-content: center; margin: 1.5em 0;">
  <div style="flex: 1 1 320px; max-width: 48%; text-align: center;">
    <img class="zoomable" src="/static/imgs/forever-toons-firetv-live.jpg" alt="Forever Toons CH 99.1 direct-playing Tiny Toon Adventures on Fire TV Omni" style="width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>Channel 99.1 blasting <strong>Tiny Toon Adventures</strong> live on the Fire TV Omni via raw <code>/stream.ts</code> (508 ms tune time, hardware-decoded).</em></p>
  </div>
  <div style="flex: 1 1 320px; max-width: 48%; text-align: center;">
    <img class="zoomable" src="/static/imgs/forever-toons-firetv-guide.jpg" alt="Homenet TV Fire TV app showing 104-channel Live Guide with ALL, OTA, INTERNET TV, and TOONS filter pills" style="width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>The custom <strong>Homenet TV</strong> Fire TV guide: Seattle OTA, Internet TV, and the dedicated <code>TOONS</code> filter one click away.</em></p>
  </div>
</div>

- **Fire TV Omni**: Both a standalone **Forever Toons** app and **CH 99.1** baked right into my custom [`libVLC`](https://www.videolan.org/vlc/libvlc.html) **Homenet TV** app (tap `Right` on the remote to skip straight to the next cartoon).
- **Samsung Q60T (Tizen 5.5)**: Native **[AVPlay](https://developer.samsung.com/smarttv/develop/guides/multimedia/media-playback/using-avplay.html)** app (`ToonsApp01.ForeverToons`)—zero browser lag.
- **Porthole (Pi 4B 7&quot; Touchscreen)**: Native [`mpv`](https://mpv.io/) playing `/stream.ts` with a live Lua OSD showing title, director, air date, and advisory banners.
- **Web Console (`https://toons.home.arpa`)**: Full mission control for browsing the vault, inspecting vision proof frames, starring favorites, and watching the next MeTV Toons DVR drop in.

That's the strange, honest duality of building a cartoon channel in your own house: half [*Starships*](https://en.wikipedia.org/wiki/Starships_(song))—pure hands-up joy, ripping discs, owning Saturday morning forever—and half [*Violent Crimes*](https://en.wikipedia.org/wiki/Violent_Crimes_(song))—suddenly seeing every shotgun, anvil, and stick of dynamite through a parent's eyes.

No licensing expirations. No algorithms. Just hit **Channel 99.1**, let the starship take off, and don't grow up in a hurry.
