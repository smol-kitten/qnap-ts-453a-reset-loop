# QNAP TS-453A: random hard resets, boot into the setup wizard, SSD bays lost after sleep

A field log of one failing QNAP TS-453A. It is public so that someone with the same symptoms can find it and compare notes.

**Status (2026-12-30): running again, cause still open.** A power drain (see below) ended the reset loop. The NAS has run 15 hours since, through one full nightly backup, with no reset. Why it started is not known. This file is updated when a test gives a result.

If you have the same or a similar fault, open an issue in this repository. Firmware version, BIOS/EC version and what fixed it (or did not) are the useful parts.

## Device

| Item | Value |
|---|---|
| Model | QNAP TS-453A (4 bays, x86, external 12 V power adapter) |
| CPU | Intel Celeron N3160 |
| BIOS | QX47AR22, dated 2016-03-31 |
| EC firmware | QX47EC24 |
| Memory | 4 GB (2 x 2 GB) |
| Firmware at the time of the faults | QTS 5.2.11.3683 build 20261114 |
| Bay 1 | 6 TB hard disk (single-disk pool) |
| Bays 2 to 4 | three 2 TB SATA SSDs, one RAID 0 pool |
| Data volume | 94 % full |
| Sleep | suspend-to-RAM (S3) on a daily power schedule until 2026-12-18, then switched off |
| "Power on after power loss" | enabled |
| Wake-on-LAN | enabled |

Not read yet: power-on hours of the disks. The QTS command-line tools on this unit do not print them.

### Firmware history (from the QTS event log)

| Date | Change |
|---|---|
| before 2026-11-12 | QTS 5.2.10.3577 build 20260731 |
| 2026-11-12 | 5.2.10.3577 to 5.2.11.3661 build 20261023 |
| 2026-12-04 | 5.2.11.3661 to 5.2.11.3683 build 20261114 (automatic update at night) |

A newer build, QTS 5.2.12.3715 build 20261216, lists this model. It is not installed. Its release notes name no fix for the faults below.

## What "healthy" looked like

The event log goes back to 2024-07-25. In those 29 months, up to 2026-12-17, it holds four entries "The system was not shutdown properly last time": 2024-10-29, 2025-05-14, 2025-08-04 and 2026-09-07. The daily sleep and wake cycle worked for the whole time.

## Timeline

All times are local (CET).

### 2026-12-17 and 2026-12-18: two SSD bays gone after wake-up, then the setup wizard

1. The NAS had been up for 9.1 days with a sleep and wake cycle each day.
2. It woke from suspend at about 10:08. On this resume the SATA links of bays 3 and 4 did not come up. The kernel log shows `SATA link down` for both ports three times, then `ata3.00: disabled` and `ata7.00: disabled`. Bays 1 and 2 linked at 6.0 Gbps as usual. Bays 3 and 4 sit on a different SATA controller than bays 1 and 2.
3. The RAID 0 pool lost two of three members: `md: md1: raid0 array has a missing/failed member`. QTS reported the pool as inactive, "hot-remove failed" for SSD 3 and "disconnected" for SSD 4.
4. A warm reboot from the web interface made it worse. The NAS came up in the **factory setup wizard** ("Smart Installation"), showed no disks, took a DHCP address in place of its static one, had SSH off and refused all logins.
5. Fix, see "Recovery" below: shut down from the wizard, then start by Wake-on-LAN. After that cold start all four disks were present, both pools were active, the configuration was back and the file systems had no errors.

Why the wizard appears: QTS keeps its configuration on a small RAID 1 that spans the data disks, not on the internal boot flash. When the disks are not detected at boot, QTS finds no configuration and offers to initialize. The data is still on the disks at that point. Starting the wizard would destroy it.

### 2026-12-18: the same again

The NAS slept in the night and woke at about 10:03. The event log repeats the day before: file system not clean, RAID group 1 inactive at 10:08, SSD 3 and SSD 4 disconnected at 10:11. A shutdown and a cold start at 10:26 brought everything back. At 11:46 the power schedule was switched off.

So the bays dropped on wake-up two days in a row, each time after a night in suspend.

### 2026-12-19 to 2026-12-28

No suspend any more. The event log has no power event and no storage error in these ten days.

### 2026-12-29: hard resets while idle

The NAS reset itself 13 times. The event log has "The system was not shutdown properly last time" at:

- 04:54
- 11:28, 11:49, 12:08, 12:35, 12:55
- about 3.5 hours without a reset
- 16:28, 16:49, 17:07, 17:31, 17:51, 18:12, 18:30

What was measured:

- In the two clusters each run lasted 14 to 23 minutes from boot to reset.
- After each reset the NAS powered on again by itself, booted normally on its static address, with all disks, both pools active and a clean journal recovery. No wizard this time.
- The persistent kernel log has no panic, no error and no shutdown sequence before any reset. The lines end and the next boot begins.
- A trace with one sample every 5 seconds ran over one full cycle. The last sample, 16 minutes after boot: load 0.2, CPU 44 °C, system 38 °C, fan about 910 rpm, 714 MB memory free, no kernel message. Five seconds later the NAS was gone.
- No sleep or power schedule was active. No suspend entry is in the log.
- Other devices on the same power strip (a server and a router) ran without a fault.

So the resets are not caused by load, heat, memory pressure or a logged software fault. They look like a power cut or a hardware reset from below the operating system.

At 18:37 the NAS was shut down cleanly (`poweroff` over SSH, about 10 minutes after a boot).

### 2026-12-29, 19:08: power drain ends the loop

The owner did a power drain:

1. Pulled the mains plug of the power adapter. The adapter stayed connected to the NAS.
2. Held the power button for 10 seconds.
3. Pressed the power button repeatedly for 10 more seconds.
4. Plugged in again and started the NAS.

Result: the NAS booted clean, with all four bays linked at 6.0 Gbps and all RAID sets active. It ran through the nightly cloud backup (22:00 to 01:13, about 3 TB scanned) and was still up 15 hours later, idle at 46 °C. Before the drain no run in the evening cluster had passed 23 minutes.

One result is not proof. But the 13 restarts before it had not helped, and the first start after the drain held. That points away from the power adapter and toward a stuck state on the mainboard, for example in the embedded controller, which keeps standby power as long as the adapter is connected.

## Recovery steps that worked

### NAS boots into the setup wizard and shows no disks

1. **Do not start the wizard and do not initialize.**
2. Find the NAS on the network. It may be on a DHCP address. Look for its MAC address in the ARP or bridge table of a router or switch (QNAP prefix `24:5e:be`).
3. Read the wizard state only: `http://<address>:8080/cgi-bin/quick/quick.cgi?todo=get_diskinfo` and `...?todo=get_apply_status`.
4. Shut down from the wizard: `http://<address>:8080/cgi-bin/quick/quick.cgi?todo=sys_shutdown`.
5. Wait until it is fully off. Then start it cold, by the power button or by Wake-on-LAN (magic packet to each of its network ports).
6. Check: static address back, all disks listed, pools active, no file system errors in the kernel log.

A warm reboot did not reset the SATA hardware. A full power-off did.

### NAS resets itself in a loop

What ended it here was the power drain described in the timeline: mains plug out, hold the power button 10 seconds, press it repeatedly for 10 seconds, plug in, start. Try that first. It costs nothing.

Before that, to protect the data:

1. Read-only first: uptime, `cat /proc/mdstat`, mounts, `dmesg`, the persistent kernel log in `/mnt/HDA_ROOT/.logs/kmsg`.
2. If each run is long enough, shut down cleanly between two resets. Each hard reset is an unclean stop with the volume mounted.
3. Leave it off until the cause is found.

## What the research found (2026-12-29)

Pages were read on 2026-12-29. Check the sources yourself before you rely on them.

- No QNAP release note ties QTS 5.2.11.3683 to random resets, a wizard boot or lost disks. Release notes: <https://www.qnap.com/en/release-notes/qts/5.2.11.3683/20261114>, <https://www.qnap.com/en/release-notes/qts/5.2.12.3715/20261216>.
- QNAP's guide for random reboots names faulty or incompatible memory and drives and asks for a memory test: <https://www.qnap.com/en/how-to/faq/article/what-to-do-if-the-nas-is-experiencing-random-reboot-hanging-shutdown>.
- A corrupt boot flash (DOM) means the NAS does not start at all. QNAP's recovery guide for x86 models covers the reflash: <https://www.qnap.com/en/how-to/faq/article/nas-recovery-guide-for-x86-based-nas>.
- BIOS and EC versions can be read with `dmidecode -s bios-version` and `hal_app --get_ec_version`: <https://www.qnap.com/en/how-to/faq/article/how-to-know-bios-and-ec-version-on-qnap-nas>.
- No documented "last reset reason" was found for x86 QTS. The only trace of a reset is the line "The system was not shutdown properly last time".

## Suspects

Ranked by how well they explain all three symptoms (lost bays after resume, wizard boot, idle resets). These are judgements, not results.

1. **Mainboard, embedded controller state**: the power drain fixed the loop at once. EC firmware QX47EC24 is the version that owners of this model family have replaced to cure a hang on reboot (a different symptom, reported in the QNAP community forum).
2. **Mainboard hardware**: power stage or capacitors, the second SATA controller or the backplane.
3. **External power adapter**: less likely now. It was not changed, and the loop ended.
4. **Firmware or EC watchdog**: the faults began 13 days after the update to 5.2.11.3683, but nothing is documented.
5. **Memory.**
6. **Clock circuit defect of this Celeron family.**
7. **Boot flash.**

## Planned tests

- [x] Power drain: the loop ended (2026-12-29).
- [x] Read BIOS and EC version, SATA link messages at boot, members of the system RAID sets: all four bays link, all sets complete.
- [ ] Does the fault come back, and after how long? Does a power drain fix it again?
- [ ] SMART data and power-on hours.
- [ ] Run with no disks installed: does it still reset?
- [ ] Known-good 12 V adapter.
- [ ] Memory test, one module at a time.
- [ ] Firmware update to 5.2.12.3715, only when the NAS stays up for more than an hour. A reset during a flash can damage the boot flash.

## Licence

Text: CC BY 4.0. No warranty. Commands that write to a NAS are at your own risk.
