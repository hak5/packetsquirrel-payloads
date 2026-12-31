# TCPDump with internal storage fallback

A Packet Squirrel Mark II adaptation of Hak5's TCPDump payload contributed by Natuworkguy. It prefers a mounted USB drive and uses internal storage when no USB drive is mounted.

Copy `payload` into `/root/payloads/switch1/payload` and retain executable permissions. Use only on networks you own or are authorized to monitor.

USB captures are stored under `/usb/loot/tcpdump`. Internal captures are stored under `/root/loot/tcpdump` with private file permissions. The internal path requires a persistent root filesystem and at least 3072 KiB available. Capture stops if available space falls below 2048 KiB.

Internal capture uses tcpdump's `-C 1 -W 1` rotation, retaining approximately 1 MB for the current run. Previous runs are retained and count against available space. The polling reserve is best effort, not a filesystem quota. USB capture uses one growing file and the same free-space stop threshold.

The default network mode is NAT, which retains standard Ethernet management. Set `CAPTURE_NETMODE` at the top of the payload if another supported mode is required. Changing network mode can restart networking and affect custom routes. Capture uses `any`, producing Linux cooked packets and potentially duplicate observations, including management traffic.

Press the hardware button to stop capture. The payload syncs storage and returns without halting the device. Internal recording causes flash wear and is intended for short captures.

Validation performed includes Bash syntax checks on a Mark II and inspection of storage and helper compatibility. End-to-end capture, rotation, USB selection and low-space behavior have not yet been verified. No credentials, server endpoints or automatic uploads are included.
