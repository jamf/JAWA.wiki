# Operating a JAWA server

On a standard install JAWA lives in `/usr/local/jawa`, runs as the `jawa` user under systemd, and sits behind nginx.

> **nginx comes from your OS.** The installer installs the distribution's own `nginx` package and writes JAWA's site config; JAWA does not bundle or pin nginx. Keep it patched with your normal OS security updates (Ubuntu and Red Hat backport fixes without changing the version number). JAWA works with any current nginx, including the nginx.org packages; it only needs nginx to proxy to `127.0.0.1:8000`.

```bash
sudo systemctl status jawa
```

```bash
sudo systemctl restart jawa
```

```bash
journalctl -u jawa.service -n 50 --no-pager
```

The application log is `data/jawa.log` (rotated at 100 MB, ten backups) and the failed-login log is `data/jawa-auth.log`. The installer log is `/var/log/jawaInstall.log`. The Log page in the console shows `jawa.log`.

To back up a server, copy `data/`, `scripts/`, and `resources/` from the install directory. To upgrade, re-run the installer on the server and choose the upgrade option; it backs up your configuration and scripts into a `jawabackup-<timestamp>` directory first. If the console is unreachable but `systemctl status jawa` shows the service running, check nginx with `sudo nginx -t` and `sudo systemctl status nginx`.

