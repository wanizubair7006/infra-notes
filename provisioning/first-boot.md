# First boot checklist

Order matters. Doing this out of sequence is how you end up locked out.

1. Add the deploy key before touching sshd.
2. Set PermitRootLogin no and PasswordAuthentication no, reload rather than restart.
3. Keep one existing session open while testing a second one.
4. Unattended upgrades on, reboot window pinned to overnight.
5. Firewall default deny inbound, allow 22 from the jump host only.

Then, and only then, the workload.
