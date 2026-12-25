# mailserver

Based on [Docker Mailserver](https://github.com/docker-mailserver/docker-mailserver).

## Setup

Override `mailserver.env` variables in `.env`.

## Updating

The image version is pinned in `docker-compose.yml`.

1. Read the [changelog](https://github.com/docker-mailserver/docker-mailserver/blob/master/CHANGELOG.md) for breaking changes.
2. Compare the new default `mailserver.env` with ours, and merge changes by hand:

   ```
   VERSION=x.y.z
   DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/v${VERSION}"
   curl -fsSL "${DMS_GITHUB_URL}/mailserver.env" | diff -u mailserver.env -
   ```

   **Do not overwrite `mailserver.env`.** Since v18 the defaults enable Rspamd and set `ENABLE_OPENDKIM=0`. We still use OpenDKIM, so outgoing mail would silently stop being DKIM-signed.
3. Compare `compose.yaml` and `setup.sh` from the same URL in the same way.
4. Back up the `mail_data`, `mail_state` and `mail_config` volumes.
5. Set the new image version in `docker-compose.yml`, then:

   ```
   docker compose pull mail
   docker compose up -d mail
   ```

6. Check `docker compose logs mail`, log in over IMAP, and confirm that a message sent from each domain passes DKIM.

## Important notes

Instead of `docker-compose start` or `docker-compose stop`, use `docker-compose down` and `docker-compose up` per DMS instructions.
