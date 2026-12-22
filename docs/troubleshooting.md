# Troubleshooting

Start with the built-in probe:

```bash
curl -fsSL https://raw.githubusercontent.com/truenas-community-sysexts/prometheus-exporters/main/get.sh \
  | sudo bash -s -- --check
```

## `No release is approved for TrueNAS train <train> yet`

`get.sh` (and `install.sh`, `uninstall.sh` or `restore.sh` run without
`--release`) only uses a release that a hardware test approved for this box's
TrueNAS train: the train is the major version from 26 on (every 27.x, RCs
included) and major.minor before that (25.10). No release is approved for this
train yet, so it stopped rather than install something untested. The message
lists the newest releases still waiting and links the open hardware-test
issues; each issue title names its train. Testing one on this train and
closing it as completed approves that release here. To install a specific
release anyway, pin it (at your own risk):

```bash
curl -fsSL https://raw.githubusercontent.com/truenas-community-sysexts/prometheus-exporters/main/get.sh \
  | sudo bash -s -- --release=vYYYY.MM.DD-rN --enable=node_exporter
```

## An exporter isn't running

1. Is it enabled? Run the `get.sh` one-liner above with `--list` in place of
   `--check`. Enable it the same way with `--enable=<name>`.
2. Check the service: `systemctl status <name>.service` and
   `journalctl -u <name>.service -b`.
3. Is the sysext merged? `systemd-sysext list` should show
   `prometheus-exporters`; if not, `sudo systemd-sysext refresh` or reboot.

## Nothing comes back after a reboot

The PREINIT script re-merges the sysext and restarts enabled exporters.

1. Run the `--check` probe above and look at "PREINIT registered" and
   "PREINIT completed this boot".
2. `journalctl -b -t prometheus-exporters-preinit` for the boot log.
3. Confirm the persistent dir exists: `ls /mnt/*/.config/prometheus-exporters/`.
4. If the registration is missing, re-run the `get.sh` one-liner above
   without `--check`.

## Nothing comes back after a TrueNAS update

Expected mid-update (`/usr` is reset); the PREINIT script restores everything on
the next boot. The image, `enabled` list, and configs live on the data pool and
are untouched by updates. If needed, re-run the `get.sh` one-liner without
`--check`; it keeps the current `enabled` list.

## A config change isn't taking effect

Configs live at `/mnt/<pool>/.config/prometheus-exporters/configs/<name>.yml`
(exposed to the unit as `/run/prometheus-exporters/configs/<name>.yml`). After
editing, restart: `sudo systemctl restart <name>.service`. `install.sh` never
overwrites an existing config, so your edits are safe across upgrades.

## Changing a port / flags

Create `/mnt/<pool>/.config/prometheus-exporters/env/<name>.env` with
`ARGS=--web.listen-address=:NNNN ...` and restart the service. See
[install.md](install.md#configuring-an-exporter).

## ipmi_exporter returns no metrics

1. Is there a BMC? `ls /dev/ipmi*`. If absent, `modprobe ipmi_devintf ipmi_si`;
   if still absent, the board likely has no BMC.
2. The bundled FreeIPMI tools must be on PATH: `command -v ipmimonitoring`
   should resolve to `/usr/sbin/ipmimonitoring`. If not, the sysext isn't
   merged.
3. Test FreeIPMI directly: `sudo ipmimonitoring`. If that fails, the exporter
   can't collect either - it's an IPMI/host issue, not the exporter.
4. For a remote BMC, you need a config file (see
   [exporters.md](exporters.md#ipmi_exporter---port-9290)).

## smartctl_exporter shows no disks

It calls the host's `smartctl` and runs as root. Confirm `smartctl --scan`
lists your disks. On some controllers you may need device-specific flags via a
config file (see the exporter's upstream README).

## A bundled FreeIPMI tool fails with a library error

The FreeIPMI binaries carry their own libraries under
`/usr/lib/prometheus-exporters/lib` with an `rpath`. `ldd /usr/sbin/ipmimonitoring`
should show no "not found". If it does, the `debian.suite` in
`tracked-versions.json` may be newer than your TrueNAS base - it should be the
*oldest* Debian base among the TrueNAS versions you run.

## An app is down after a reboot: `no such file or directory`

`sudo docker inspect <container> --format '{{.State.Error}}'` names a file under `/usr`, often
one of NVIDIA's. The container started while a boot script was merging a sysext, which takes the
files of all merged sysexts away for a moment. Start it again from the Apps UI or with
`sudo docker start <container>`.

Current releases make Docker wait for the boot scripts, for at most 60 seconds. Every installed
sysext from this org does this for all of them, so one up-to-date sysext is enough, as long as
its boot script runs before Docker starts. To see whether Docker waited on this boot:

```bash
systemctl show docker.service -p ExecStartPre   # names ix-preinit.service
```
