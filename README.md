# VORTID Identity Platform · Tester guide

**1.1.0-beta.3** · Linux x86-64 · Docker Compose

[Download beta 3](https://github.com/myidselfverify/VORTID-Tester-Releases/releases/tag/v1.1.0-beta.3) · [Test checklist](TESTING.md) · [Report a bug](https://github.com/myidselfverify/VORTID-Tester-Releases/issues/new/choose)

Choose **one** installation path. If your team already runs beta 2, [upgrade the existing environment](#upgrade-from-beta-2) to keep its data. For an empty test host, [install a new environment](#install-a-new-environment). If you only need to test the browser interface, ask your test coordinator for the test URL and your own sign-in details.

This build adds icon tiles across the workspaces, policy and report libraries, and both single sign-on selectors. It also updates the names shown for Vortid services. Use an isolated lab with synthetic identities and sandbox integrations. Changes to connected systems and outgoing messages can be real.

## Before you start

- Use a Linux x86-64 Docker host with Docker Engine, Docker Compose v2.24 or later, Bash, tar, gzip, sha256sum and flock. The download commands use curl. Allow 8 GB of RAM and at least 20 GB of free disk for a small test. Reserve extra space for backups, images and a full copy of your test data before upgrading.
- Use a Docker-enabled operator account on the host. Keep its private installation directory and the Docker volumes on persistent storage.
- For a new installation, choose a stable DNS name or IPv4 address reachable from the test browser and the containers. Allow TCP 18443 only from the test network. Use a DNS name for passkey testing. The installer rejects localhost and 127.0.0.1.
- The archive includes all eight Docker images. The automatic GitHub source archives contain only the documentation and issue template. No production users, passwords, certificates from the live installation or connected services are supplied.

## Download and verify

Run these commands in Bash on the Docker host. They create a private download folder and extract a new, versioned directory. If any check fails, stop here. Leave existing release directories intact.

```bash
(
  set -eu
  umask 077
  mkdir -p "$HOME/vortid-test"
  cd "$HOME/vortid-test"
  name=VORTID-Identity-Platform-1.1.0-beta.3-linux-amd64
  url=https://github.com/myidselfverify/VORTID-Tester-Releases/releases/download/v1.1.0-beta.3
  test "$(uname -m)" = x86_64
  docker info >/dev/null
  docker compose version
  test ! -e "$name"
  curl -fLO "$url/$name.tar.gz.sha256"
  curl -fLO "$url/$name.tar.gz"
  sha256sum -c "$name.tar.gz.sha256"
  tar -xzf "$name.tar.gz"
  cd "$name"
  sha256sum -c --quiet SHA256SUMS
  echo "Ready to install or upgrade"
)
```

If you download in a browser, place the two files ending in `.tar.gz` and `.tar.gz.sha256` in `$HOME/vortid-test` and omit the two curl commands. Check the bundle hash against the one on the release page.

## Install a new environment

1. Complete [Download and verify](#download-and-verify). Replace `identity.example.test` with the DNS name of your Docker host. Keep the host, port and project name stable. Each independent installation needs its own private directory, unused port and unique project name.

```bash
cd "$HOME/vortid-test/VORTID-Identity-Platform-1.1.0-beta.3-linux-amd64" &&
./vortid.sh up --host identity.example.test --port 18443 --project vortidqa &&
./vortid.sh status &&
./vortid.sh verify
```

2. Wait for verification to succeed. The first start may take several minutes. Expect seven running services. The eighth image handles setup and verification.
3. Transfer only `.state/ca.crt` through a trusted channel to your dedicated test browser. Trust this installation's public CA certificate there. Open the HTTPS address printed by the installer, for example `https://identity.example.test:18443`. Resolve any certificate or hostname warning before signing in.
4. Sign in as **vadmin**. Read the unique temporary password from `.state/initial-admin-password` in a private terminal on the host. Change it when prompted. Enroll a passkey or authenticator app, confirm you can sign in again, then remove the temporary password file. Never share this password with testers. Give each tester an individual account.
5. Open **Administration → System Administration** to set up sandbox email, MFA, alert contacts and logging. Connect only test applications and directories. SMS requires an enabled Twilio configuration. Keep a working administrator session available while testing authentication changes.

## Upgrade from beta 2

Use this path for **1.1.0-beta.2 → 1.1.0-beta.3** on the same Docker host. If you still have beta 1, follow the [beta 2 upgrade guide](https://github.com/myidselfverify/VORTID-Tester-Releases/blob/v1.1.0-beta.2/README.md) first. Schedule downtime and ask testers to pause changes.

1. Record a synthetic user, an application and a request to check afterward. In the existing installation directory, run `./vortid.sh verify` and record the absolute directory with `pwd -P`. Run `./vortid.sh stop`.
2. Back up the **entire old directory**, including hidden files, and all four attached volumes for the database, directory data, directory configuration and account receipts. Use a protected, encrypted host snapshot or your existing backup procedure. Include any separate storage holding Docker volumes. Verify that you can restore it and protect the keys separately.
3. From the old directory, run `./vortid.sh up && ./vortid.sh verify`. **Leave beta 2 running** so the upgrade can identify its volumes. Keep users off the system until acceptance.
4. Complete [Download and verify](#download-and-verify) for beta 3 in a separate directory. Use the same Docker account. Replace the sample path below with the absolute beta 2 directory you recorded. Run the upgrade from the newly extracted beta 3 directory. Do not start a fresh beta 3 instance first.

```bash
previous=/srv/vortid/VORTID-Identity-Platform-1.1.0-beta.2-linux-amd64
cd "$HOME/vortid-test/VORTID-Identity-Platform-1.1.0-beta.3-linux-amd64" &&
./upgrade.sh "$previous" &&
./vortid.sh status &&
./vortid.sh verify
```

5. Keep the terminal open. The script checks the images, stops beta 2, copies and verifies the installation state and four volumes, and starts beta 3 on the same URL and project. Sign in with your **existing account and MFA**. Verify the recorded data, integrations and new workspace tiles before resuming work.
6. Use the **beta 3 directory** for future commands. Retain the old directory, images, backup and volumes for rollback. Never extract over a running installation, delete hidden state, run `docker compose down -v` or prune volumes.

### Rollback

If the upgrade fails after shutdown, the script attempts to restart the previous release. Read its output and check which release is active before intervening. To roll back a completed upgrade, pause writes, run `./vortid.sh stop` from beta 3, then run `./vortid.sh up && ./vortid.sh verify` from the original beta 2 directory. Confirm sign-in and the original test data. Changes made after the upgrade remain on the beta 3 volumes and are not merged into beta 2. Preserve both sets if you need help.

## Daily use and troubleshooting

Run these commands from the active release directory.

| Task | Command |
| --- | --- |
| Check services | `./vortid.sh status` |
| Verify the installation | `./vortid.sh verify` |
| Pause and keep data | `./vortid.sh stop` |
| Resume | `./vortid.sh up && ./vortid.sh verify` |
| Inspect recent logs privately | `./vortid.sh logs` |

If the first start is interrupted, fix the reported issue and rerun `./vortid.sh up` from the same directory. For sign-in or redirect problems, check the configured hostname, network access from containers, published port, host clock and browser trust. For checksum failures, download the matching release files again.

Work through the [test checklist](TESTING.md). For ordinary bugs, [open one issue per problem](https://github.com/myidselfverify/VORTID-Tester-Releases/issues/new/choose) with the beta version, browser, steps and expected and actual results. Keep logs, personal information, QR codes, keys, installation files and credentials out of public issues. Report security concerns privately to your test coordinator.
