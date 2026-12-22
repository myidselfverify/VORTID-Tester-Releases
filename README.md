# VORTID Identity Platform

**Tester release 1.1.0-beta.2 · Linux x86-64 · Docker Compose**

[Download the Docker bundle and checksum](https://github.com/myidselfverify/VORTID-Tester-Releases/releases/tag/v1.1.0-beta.2) · [Testing checklist](TESTING.md) · [Report an issue](https://github.com/myidselfverify/VORTID-Tester-Releases/issues/new/choose)

Use an isolated test host with synthetic data and sandbox integrations. This preview runs the application, HTTPS gateway, Keycloak, PostgreSQL, OpenLDAP, remote account worker and Windows permissions worker. An eighth image handles setup and verification. The release includes all eight images. The GitHub source-code ZIP contains the guides alone.

## Install a new environment

Allow 8 GB RAM and 20 GB free disk space for a small test. Plan additional space for backups and upgrades. Install Docker Engine with Docker Compose v2.24 or later, Bash, tar, gzip, sha256sum and flock. Use a Docker-enabled operator account. Restrict inbound TCP 18443 to your test network. Choose a stable DNS name or reachable IPv4 address for this host. It must work from both your browser and Docker containers, including on the published port.

1. Download the two assets ending in `.tar.gz` and `.tar.gz.sha256` into a private directory. Open a terminal there. Verify the checksum **before** extracting. Stop if verification fails.

```bash
bundle=VORTID-Identity-Platform-1.1.0-beta.2-linux-amd64
sha256sum -c "$bundle.tar.gz.sha256" && tar -xzf "$bundle.tar.gz"
cd "$bundle"
docker compose version
```

2. Replace `identity.example.test` with your actual hostname. Keep this hostname, port and project name stable. For a second independent environment use another directory, unique project name and unused port.

```bash
./vortid.sh up --host identity.example.test --port 18443 --project vortidqa
./vortid.sh status
./vortid.sh verify
```

3. Wait for a successful health check. Transfer **only** the public CA certificate `.state/ca.crt` over a trusted channel and trust it in your dedicated test browser. Open `https://identity.example.test:18443` using the hostname you chose. Check the certificate and hostname before signing in.
4. Sign in as **vadmin** with the unique temporary password from `.state/initial-admin-password` on the Docker host. Read it in a private terminal. Choose a new password when prompted. Confirm you can sign in again, then remove the temporary password file. Set up a passkey or authenticator app and test it before requiring MFA for anyone else.
5. Configure your own test services. Start with System Administration, then open Applications & services. Each installation starts with one administrator and its own keys. External directories, mail, SMS and relying parties require separate test accounts.

## Run and troubleshoot

Run commands in the active release directory. `./vortid.sh stop` keeps the data and `./vortid.sh up` resumes it. Check `./vortid.sh status` and `./vortid.sh verify` after a restart. Review `./vortid.sh logs` privately if a service fails. For a sign-in redirect or TLS error check DNS from the host and containers, clock synchronization, firewall rules and trust in the installation CA. For an interrupted first install correct the issue and rerun `up` in the same directory.

## Update without resetting data

For an existing 1.1.0-beta.1 installation, use the procedure below to move to 1.1.0-beta.2. Use a maintenance window. Check the next release notes for supported starting versions. Keep the old release, Docker images, configuration and volumes. Never extract over the active directory or run `docker compose down -v` or a volume prune.

1. Record a test user, application and request to compare later. Stop writes. Run `./vortid.sh stop` and take a consistent, encrypted backup of the entire installation directory including hidden files, plus the four Docker volumes for PostgreSQL, LDAP data, LDAP configuration and account receipts. Protect the encryption keys separately. Verify the backup, then run `./vortid.sh up` and `./vortid.sh verify` in the current directory.
2. Allow free space for a second copy of all data and the new images. Verify and extract the **new** release into a separate directory on the same Docker host. Change into that fresh directory. Leave the previous installation running. Replace the sample path with its absolute path.

```bash
./upgrade.sh /srv/vortid/previous-release
./vortid.sh verify
```

3. The upgrade checks images, stops the previous stack, copies and verifies the state and four volumes, and starts the new release with the same address and project. Keep the terminal open. Confirm the recorded data, administrator sign-in and integrations before resuming testing. Run future commands from the new directory. Retain both directories and their volumes through acceptance.

**Rollback.** On failure after shutdown the script attempts to restart the previous installation. Read its output and check status before intervening. For a manual rollback after an upgrade, stop the new installation from its directory. Switch to the previous directory and run `./vortid.sh up` followed by `./vortid.sh verify`. This returns to the pre-upgrade data. Later writes remain on the new volumes and are not merged. Keep both copies if recovery needs investigation.

Never publish the installation folder, credentials, logs, keys, backups or data volumes. [Send sanitized feedback](TESTING.md) with the exact release version.
