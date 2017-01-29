When deploying your Kitto dashboards to a Linux systemd enabled machine you'll want to have a unit file to manage the Kitto application.

You can use the following as a sample to base yours:


```toml
[Unit]
Description=Kitto Server

[Service]
Type=simple
User=deployer
User=deployer
EnvironmentFile=/etc/default/kitto
ExecStart=/usr/local/bin/elixir --no-halt --no-compile --no-deps-check --name kitto@127.0.0.1 -S mix kitto.server
WorkingDirectory=/var/www/apps/kitto
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Place your unit file at `/etc/systemd/system/kitto.service`

Enable it:

```bash
systemctl daemon-reload
systemctl enable kitto.service
```

```bash
systemctl start kitto
```

```bash
systemctl stop kitto
```

```bash
systemctl restart
```

You may then tail log of the running Kitto server using:

```bash
journalctl -u kitto -f
```