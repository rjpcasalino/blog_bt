---
title: 'Up and Running with NixOS on the ThinkPad X13s'
layout: post
---

The Lenovo ThinkPad X13s (`SC8280XP`) is ARM64, fanless, and has a keyboard that pleases the fingertips. I got it secondhand three years ago? I don't remember, but I was excited because it promised running local models would be easy and fun and all that crap. Removing Windows was easy enough, though getting it back is a pain. I could not figure out how to build a custom ISO from a Nix flake back then, so I went with Ubuntu. That was OK, except the battery drained like a tub when the lid was closed, and it just was not what I wanted. Getting NixOS on there was the dream, so I set it aside and moved on to other things. Now we're entering a new age of technological advance, and I can have a cloud model like Gemini 3.8 Flash do some of the heavy engineering. The computer is smarter than me and thinks faster. I spent an hour or two with it and now this ThinkPad runs NixOS, with its little red dot breathing. Assisted Intelligence! That's the new two words.

What follows is a write-up by the model based on notes taken while getting the ThinkPad up and running with NixOS. I hope you find this post useful.

<hr>

Later on I read back through some old threads and learned this laptop is covered in [`nixos-hardware`](https://github.com/NixOS/nixos-hardware), which you should pull into your flake to avoid the redundant work I had the AI do. Tracking [NixOS/nixos-hardware#1751](https://github.com/NixOS/nixos-hardware/pull/1751) is also wise if you plan to keep using this hardware. Funny to think not two years ago I was frustrated that I could not figure out how to copy another Nixer's custom flake using [jhovold's](https://github.com/jhovold/linux) branch. I felt like a fool, and I am, but at least now it works and I can deploy NixOS on this machine. The touchscreen is a nice feature, and I hope to find useful applications for it to take us out of the 1970s and 1980s and dream of life beyond the terminal, unless something goes very wrong.

<hr>

First, don't run your root filesystem off USB-C. Between Qualcomm's DWC3 controller choking on UAS queues and the Foxconn 5G modem pulling a power blip on the PMIC rail that resets the left Type-C port, `ext4` will abort its journal and leave you crying in the rain. Install straight to internal NVMe (`/dev/nvme0n1`).

Second, mainline Linux needs the right DTB (`sc8280xp-lenovo-thinkpad-x13s.dtb`), Lenovo's firmware blobs under `/lib/firmware/qcom/sc8280xp/LENOVO/21BX/` for the Adreno 660 GPU and DSPs, and [Johan Hovold's](https://github.com/jhovold/linux) power fixes<sup id="fnref:1"><a href="#sup1">[1]</a></sup> so the battery doesn't burn 15W pretending to sleep:

    boot.loader.systemd-boot.extraFiles = {
      "dtbs/x13s-${config.boot.kernelPackages.kernel.version}.dtb" =
        "${config.boot.kernelPackages.kernel}/dtbs/qcom/sc8280xp-lenovo-thinkpad-x13s.dtb";
    };

    boot.kernelParams = [
      "dtb=dtbs/x13s-${config.boot.kernelPackages.kernel.version}.dtb"
      "clk_ignore_unused"
      "pd_ignore_unused"
      "arm64.nopauth"
      "mem_sleep_default=s2idle"
    ];

    # Qualcomm fTPM isn't exposed to mainline; don't wait 90s for it
    systemd.tpm2.enable = false;
    boot.initrd.systemd.tpm2.enable = false;

With `s2idle` working, standby drops to ~`0.4W`. Whatever you do, **do not** run `rtcwake`. On `SC8280XP`, the PMIC RTC alarm registers (`pm8xxx-rtc`) belong to TrustZone firmware. Touch `/dev/rtc0` and TrustZone traps immediately, crashing straight into the UEFI menu. Just close the lid.

<hr>

Unlike x86 ThinkPads that talk to the Embedded Controller over LPC (`thinkpad_acpi`), the X13s hangs its EC off an I2C bus (`0x28`). If you want the red ThinkPad dot to breathe during sleep and go solid on wake, poke register `0x80` with `i2ctransfer`:

    powerManagement = {
      enable = true;
      powerDownCommands = ''
        BUS=$(basename $(ls -d /sys/devices/platform/soc@0/ac0000.geniqup/a80000.i2c/i2c-* 2>/dev/null | head -n 1) | sed "s/i2c-//")
        [ -n "$BUS" ] && ${pkgs.i2c-tools}/bin/i2ctransfer -y "$BUS" w5@0x28 0x03 0x80 0x00 0x01 0x55 || true
      '';
      resumeCommands = ''
        BUS=$(basename $(ls -d /sys/devices/platform/soc@0/ac0000.geniqup/a80000.i2c/i2c-* 2>/dev/null | head -n 1) | sed "s/i2c-//")
        [ -n "$BUS" ] && ${pkgs.i2c-tools}/bin/i2ctransfer -y "$BUS" w5@0x28 0x03 0x80 0x00 0x01 0xAA || true
      '';
    };

Spoof your factory Wi-Fi and Bluetooth MACs via `udev` and `btmgmt`, set `services.fprintd.enable = true`, and toss `msm`, `panel-edp`, and `phy-qcom-qmp-pcie` into `boot.initrd.kernelModules`. Wayland, Sway, audio, and GPU acceleration all hum right along.

<hr>

## Update (December 2026): One Month In on Linux 7.4-rc5 and `nixos-hardware` PR #1751

A month of daily-driving this X13s (`arty`) on NixOS unstable pushed almost all of the manual glue above into [`nixos-hardware` PR #1751](https://github.com/NixOS/nixos-hardware/pull/1751) (pinned to commit `9685e10`) running **Linux `7.4.0-rc5`** (`linuxPackages_testing`) with **Hyprland**. A surprising amount of the original hacks are now obsolete, and a few new sharp edges turned up along the way.

### What You Can Throw Away Now

<ul>
<li><strong>Manual DTB copying &amp; <code>dtb=</code> kernel param:</strong> The <code>nixos-hardware</code> module wires up <code>hardware.deviceTree</code> directly so <code>systemd-boot</code> installs the DTB itself.</li>
<li><strong>Vendored firmware blobs &amp; uncompressed <code>.zst</code> workarounds:</strong> Upstream <code>linux-firmware</code> (via <code>enableRedistributableFirmware</code>) now ships byte-identical <code>qcom/sc8280xp/LENOVO/21BX</code> and <code>a660_*</code> blobs—and a <em>newer</em> <code>audioreach-tplg.bin</code> (29,496 vs. 24,296 bytes) that our vendored copy was accidentally overriding. Battery/charging also moved to the in-kernel <code>qcom_pd_mapper</code>, so default zstd firmware compression works out of the box.</li>
<li><strong>Manual Wi-Fi/BT MAC scripts:</strong> Handled declaratively by the module—just set <code>hardware.lenovo.x13s.wifiMAC</code> and <code>bluetoothMAC</code> if you want to keep your factory addresses so DHCP leases and BlueZ pairings survive rebuilds.</li>
<li><strong>The <code>i2ctransfer</code> breathing-LED hack:</strong> Replaced by the in-kernel <code>lenovo_thinkpad_x13s</code> EC driver (below), which exposes native <code>/sys/class/leds/platform::kbd_backlight</code> and pulses the red lid dot directly in <code>x13s_suspend</code> / <code>x13s_resume</code>.</li>
</ul>

### All Five 7.4-rc Patchsets Verified on Hardware

With PR #1751 imported, enabling the five 7.4-compatible kernel patchsets brings the X13s remarkably close to a first-class Linux laptop:

<pre><code>hardware.x13s.patches = {
  camera.enable = false;    # out-of-tree patch is 6.18-only
  deepsleep.enable = true;  # PCIe/USB/PHY CX vote dropping + GMU power gating
  ec.enable = true;         # in-kernel EC driver: kbd_backlight + lid breathing LED
  mst.enable = true;        # DisplayPort Multi-Stream Transport (docks / daisy-chain)
  suspend.enable = true;    # PCI0 BCM interconnect keepalive across s2idle
  tpm.enable = true;        # Qualcomm QSEECOM dTPM driver (/dev/tpm0, /dev/tpmrm0)
};</code></pre>

<p>Real-world numbers on <code>7.4.0-rc5</code>: <code>qcom_qseecom</code> brings up <code>/dev/tpm0</code> and <code>/dev/tpmrm0</code> cleanly (keep <code>systemd.tpm2.enable = false</code> so boot doesn't stall waiting on measured UKI policies), active desktop power draw under Hyprland sits around <code>4.4W</code> on the <code>48.5Wh</code> battery, and multi-hour <code>s2idle</code> lid-close cycles wake cleanly every time.</p>

### Kernel 7.x &amp; Daily-Driver Gotchas

<table>
<thead>
<tr><th>Area</th><th>What Broke</th><th>Fix in <code>arty.nix</code></th></tr>
</thead>
<tbody>
<tr>
  <td><strong>Kernel &ge; 7 initrd</strong></td>
  <td>Keeping <code>msm</code> force-loaded in <code>boot.initrd.kernelModules</code> clashes with 7.x power-sequence ordering</td>
  <td>Drop <code>msm</code> from initrd on kernel &ge; 7; add <code>pwrseq-qcom-wcn</code> and <code>pci-pwrctrl-pwrseq</code> instead</td>
</tr>
<tr>
  <td><strong>Unprovisioned 5G WWAN</strong></td>
  <td>Idle Foxconn 5G modem pulls power spikes and drains standby battery</td>
  <td>Blacklist <code>mhi_pci_generic</code>, <code>mhi_wwan_mbim</code>, <code>mhi_wwan_ctrl</code> and set <code>systemd.services.ModemManager.enable = false</code></td>
</tr>
<tr>
  <td><strong>TrackPoint</strong></td>
  <td>X13s TrackPoint is I2C/HID, not legacy PS/2</td>
  <td>Set <code>hardware.trackpoint.enable = false</code></td>
</tr>
<tr>
  <td><strong>Mute LED desync</strong></td>
  <td>Pressing <code>XF86AudioMute</code> while locked flips the EC mute LED without toggling WirePlumber</td>
  <td>Bind <code>XF86AudioMute</code> with <code>{ locked = true }</code> in Hyprland so audio state stays in sync with the LED</td>
</tr>
<tr>
  <td><strong>Fingerprint + lockscreen</strong></td>
  <td><code>pam_fprintd</code> blocks password typing for 30s inside <code>hyprlock</code> / <code>swaylock</code></td>
  <td>Set <code>security.pam.services.hyprlock.fprintAuth = false</code> (and <code>swaylock</code>) and use <code>hyprlock</code>'s native concurrent D-Bus fingerprint block</td>
</tr>
</tbody>
</table>

### Cross-Compiling Fast, Rebuilding on the Road

<p>Compiling a patched <code>7.4-rc</code> ARM64 kernel natively on the X13s takes a while. Wrapping the cross-compiled kernel in <code>lib.mkDefault</code> lets my x86_64 NixOS desktop build and push <code>#arty</code> in ~10–12 minutes while keeping an <code>#arty-native</code> flake output that overrides <code>boot.kernelPackages</code> with <code>lib.mkForce pkgs.linuxPackages_testing</code> for rebuilding away from home:</p>

<pre><code># Default target (#arty): fast x86_64 -&gt; aarch64 cross-compile from desktop
boot.kernelPackages = lib.mkDefault (
  (import pkgs.path { system = "x86_64-linux"; })
    .pkgsCross.aarch64-multiplatform.linuxPackages_testing
);</code></pre>

<p>We also wired up a matching <code>#x13s-iso</code> flake package using the same <code>7.4-rc</code> + PR #1751 stack, so reinstalling or helping someone else bootstrap an X13s no longer means hand-crafting DTBs on a USB stick.</p>

Nix is nix and so are you.

- - -

<div class="footnotes">
<li><sup id="sup1"><a href="#fnref:1">[1]</a></sup> <small>At the end of kernel boot, Linux disables unclaimed clocks and power domains, crashing the <code>SC8280XP</code> if firmware or late-loading initrd modules (like <code>msm</code> or QMP PHYs) haven't claimed them yet; Hovold wired up the proper DTB dependency graphs while <code>clk_ignore_unused</code> and <code>pd_ignore_unused</code> act as a safety net. For Modern Standby (<code>s2idle</code>), every active voter on Qualcomm's RPMH power domains and interconnects must release its vote during suspend or the SoC stays awake burning 10-15W. Hovold patched the interconnect, DWC3/QMP combo PHY, and PCIe drivers to release their power votes on suspend, and mapped the Power Domain Controller (PDC) wakeup interrupts so the lid and I2C keyboard can actually wake the machine from deep sleep (~0.4W).</small></li>
</div>
