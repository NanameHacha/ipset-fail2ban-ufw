## How to Install ##

1. Install `ipset`.
```bash
apt update && sudo apt install ipset
ipset --version
```
2. Install ipset config patch.
```bash
patch --batch --forward --fuzz=0 --no-backup-if-mismatch -d / -p0 -i /path/to/your/ufw-sshd-ipset.patch &&
chmod +x /etc/ufw/before.init &&
ufw reload
```
3. Drop `sshd-ipset.conf` into action config folder, such as `action.d`.
4. Drop `zz-sshd-ipset.local` in jail config folder, such as `jail.d`.
5. Run commands below.
```bash
fail2ban-client -t &&
fail2ban-client reload --restart sshd
```
## Check List
```bash
ipset list f2b-sshd4
ipset list f2b-sshd6
```

## The Number of IP Limitation

The default storage limit for the number of IP addresses is 65536, which is usually sufficient. If you need a higher limit, you can modify the configuration in the patch file or use the following example command to increase the capacity.

```bash
(
  set -o pipefail
  ipset create f2b-sshd4-new hash:ip family inet maxelem 81920 &&
  ipset save f2b-sshd4 |
    sed -n 's/^add f2b-sshd4 /add f2b-sshd4-new /p' |
    ipset restore &&
  ipset swap f2b-sshd4 f2b-sshd4-new &&
  ipset destroy f2b-sshd4-new
)
```

```bash
(
  set -o pipefail
  ipset create f2b-sshd6-new hash:ip family inet6 maxelem 81920 &&
  ipset save f2b-sshd6 |
    sed -n 's/^add f2b-sshd6 /add f2b-sshd6-new /p' |
    ipset restore &&
  ipset swap f2b-sshd6 f2b-sshd6-new &&
  ipset destroy f2b-sshd6-new
)
```
