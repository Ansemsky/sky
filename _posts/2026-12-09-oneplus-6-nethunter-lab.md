---
title: "The Drawer Phone: Turning a 2018 OnePlus 6 Into a Portable Security Lab"
date: 2026-12-09
categories: [China Years]
excerpt: "I found an old OnePlus 6 in a drawer and spent a day turning it into a Kali Linux security lab. It fought me at every step. Here's what actually happened."
---

I found a OnePlus 6 in a drawer this week. Seven years old, Snapdragon 845, 8GB of RAM. In 2018 it was a flagship. In 2026 it's a paperweight — unless you know what to do with it.

I decided to turn it into a portable security lab: LineageOS, NetHunter, Kali Linux, root. A phone that can run nmap, test my own networks, and do it all from my pocket. What followed was a full day of flashing, bootloops, and one bug that took hours to find because I trusted a screen instead of a log.

This is what actually happened.

## The flash

The phone was on HydrogenOS 10, Android 10. LineageOS 22.2 needs Android 11 firmware first. That meant a detour through Qualcomm's EDL mode — the 9008 emergency download mode — to flash OxygenOS 10, then a local upgrade to OxygenOS 11, then unlock the bootloader, then flash LineageOS recovery, then sideload LineageOS 22.2 itself.

The `fastboot reboot recovery` command returned OKAY twice and did nothing. I ended up in recovery through the bootloader menu, the old-fashioned way: volume down, power, wait. Some things you just do with your hands.

LineageOS 22.2 booted. Clean Android 15, no Google apps, no bloat. The phone felt new again.

## NetHunter, the hard way

The official NetHunter package for this phone is a full AIO zip — kernel, apps, chroot, everything. I flashed it. The phone bootlooped.

I flashed it again. Bootlooped again. The full AIO is built for Android 12 and below. On Android 15, it hangs the boot.

The fix came from the community: flash *only the kernel* from inside the AIO zip. The kernel package is nested in there — a separate zip with the NetHunter kernel (Loukious, in this case) and nothing else. Flash just that, reboot, confirm LineageOS still boots, then install everything else by hand.

It worked. Kernel verified: `4.9.337+`, Loukious build, not stock. The phone booted to the desktop with a custom kernel and no drama.

Magisk was next. Recovery sideload of Magisk failed three times. Direct install failed too. What finally worked was the old reliable method: extract the stock `boot.img` from the LineageOS payload, patch it in the Magisk app, flash the patched image to the current slot. Root confirmed, `uid=0`, Magisk 31.1, daemon running.

NetHunter Store, NetHunter app, Terminal, and KeX went in through adb. BusyBox came as a Magisk module, which fixed the app's "no busybox detected" error. The Kali chroot — a full 1.8GB rootfs — downloaded and extracted to `/data/local/nhsystem/kali-arm64/`. I ran nmap from inside the chroot. It worked.

At this point I had a phone running LineageOS 22.2, a NetHunter kernel, Magisk root, and a full Kali Linux chroot. The lab was built.

## The VPN detour that broke everything

Then I made the mistake that cost me the evening.

The phone had no VPN, and Kali would need one. So I set up sing-box — a proxy core — as a system-level daemon with a TUN interface, using my existing server. It worked. Exit IP confirmed, websites loading. Then I tried to add Tailscale for remote access, and Tailscale would not connect. The Connect button did nothing. It flashed and reverted.

I spent an hour blaming Tailscale. I read GitHub issues. I found a real bug report about a stale VPN flag. I uninstalled the sing-box app. I force-stopped Tailscale and reopened it. Nothing worked.

Then the user — me, in this case, talking to my own setup — said the thing that cracked it: *I think it's something we broke when we set up the system-level service.*

He was right. I checked. IPv6 was still disabled on the phone, even after a reboot. The sing-box Magisk module — the one I thought I'd deleted — was still installed. Its startup script ran on every boot: disable IPv6, start the sing-box daemon. The daemon's TUN grabbed the VPN slot, and Tailscale couldn't get it. The `rm` command I'd used to delete the module had silently failed; the module directory was still there, service script intact.

The fix was to install a neutralizer module over the top of it — same module ID, higher version, with a startup script that does nothing except re-enable IPv6. Magisk treated it as an update and replaced the old module on the next reboot. After rebooting, IPv6 was back, the daemon was gone, and Tailscale connected.

The lesson is one I keep relearning: **imported does not mean active, and deleted does not mean gone.** Verify with logs and live state, not with what the screen says or what you think you did. I should have checked the module list before I blamed Tailscale.

## The Tailscale wall

Even with Tailscale connected, I hit a second wall. The phone could ping other devices on the tailnet. It could even SSH to its own Tailscale address. But no other device could SSH *into* the phone. The port was open, the daemon was listening, the firewall was wide open — and inbound TCP just died.

A second pair of eyes found it: the official Android Tailscale client runs entirely in userspace. It uses Android's VpnService and a userspace network stack. It creates a `tun1` interface, not a kernel `tailscale0`. The userspace stack handles outbound connections the phone's apps initiate. It does not forward inbound TCP from other devices on the tailnet to local services. That's a design limitation, not a misconfiguration.

The fix is to run the Linux `tailscaled` inside the Kali chroot, as root, with the kernel TUN device (`/dev/net/tun` exists on this phone). That creates a real `tailscale0`, and inbound connections work. The cost: the phone registers as a second node on the tailnet, the Android Tailscale VPN has to be off while the Linux one runs, and login needs a browser authorization tap.

I haven't done that step yet. It's the next move.

## Making Kali speak Chinese

The last piece was the interface. Kali defaults to English. I installed the Chinese locale and the Noto CJK fonts, generated `zh_CN.UTF-8`, set it as the default, and installed fcitx5 with the Chinese addons for input. The desktop will be Chinese next time KeX starts.

## What I ended up with

A 2018 phone, running:

- LineageOS 22.2 (Android 15), clean
- NetHunter kernel, Magisk root
- Full Kali Linux chroot with nmap and the standard toolset
- Tailscale connected (outbound working, inbound pending the tailscaled fix)
- Chinese interface and input

Total cost: nothing but time. The phone was already mine, the software is all free, and the server it talks to was already running.

## What I'd do differently

**Check the logs before theorizing.** The IPv6 problem was visible in one command. I spent an hour reading GitHub issues about a Tailscale bug that wasn't the cause.

**Never trust a delete you didn't verify.** The `rm` that "removed" the sing-box module didn't. One `ls` would have caught it.

**Know your tools' limits before you build on them.** The Android Tailscale client's userspace mode is fine for a phone that only needs outbound access. It's the wrong tool for a device you want to SSH into. I should have checked that before I built the whole remote-access plan around it.

The phone is in my pocket now, running Kali. It took a day, two bootloops, one phantom module, and a lesson in reading logs. That's about right for this kind of project.
