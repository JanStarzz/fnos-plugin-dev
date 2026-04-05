# fnOS Plugin Config Templates

All placeholders: `{plugin-name}`, `{display-name}`, `{port}`, `{AppName}` (PascalCase of plugin-name), `{desc}`.

## manifest

```
appname         = {plugin-name}
version         = 1.0.0
display_name    = {display-name}
platform        = x86
maintainer      = {display-name}
maintainer_url  = https://github.com/user/repo
distributor     = user
distributor_url = https://github.com/user/repo
desktop_uidir   = ui
desktop_applaunchname = {plugin-name}.Application
service_port    = {port}
checkport       = false
desc            = {desc}
source          = thirdparty
checksum        =
```

## config/privilege

For apps needing hardware access (USB, GPU):
```json
{
    "defaults": {
        "run-as": "root"
    }
}
```

For normal apps:
```json
{
    "defaults": {
        "run-as": "package"
    },
    "username": "{plugin-name}",
    "groupname": "{plugin-name}"
}
```

## config/resource

```json
{
    "port-config": {
        "protocol-file": "{AppName}.sc"
    },
    "systemd-unit": {
    }
}
```

## ui/config

```json
{
    ".url": {
        "{plugin-name}.Application": {
            "title": "{display-name}",
            "desc": "{desc}",
            "icon": "images/{0}.png",
            "type": "url",
            "port": "{port}",
            "protocol": "http",
            "url": "/",
            "allUsers": true
        }
    }
}
```

## wizard/config

```json
[
    {
        "stepTitle": "{display-name}",
        "items": [
            {
                "type": "text",
                "field": "wizard_port",
                "label": "Web UI 端口",
                "initValue": "{port}",
                "rules": [
                    { "required": true, "message": "请输入端口号" },
                    { "pattern": "^[0-9]+$", "message": "端口必须是数字" }
                ]
            }
        ]
    }
]
```

## {AppName}.sc (firewall)

```
[{display-name}]
title="{display-name}"
desc="{display-name}"
port_forward="yes"
src.ports="{port}/tcp"
dst.ports="{port}/tcp"
```

## fnOS Runtime Environment Variables

| Variable | Path | Purpose |
|----------|------|---------|
| `TRIM_APPNAME` | — | App name from manifest |
| `TRIM_APPDEST` | `/vol*/@appcenter/<appname>` | Where app.tgz is extracted |
| `TRIM_PKGVAR` | `/vol*/@appdata/<appname>` | Writable data directory |
| `TRIM_PKGETC` | `/vol*/@appconf/<appname>` | Config directory |
| `TRIM_PKGHOME` | `/vol*/@apphome/<appname>` | Home directory |
| `TRIM_SERVICE_PORT` | — | Service port number |
| `TRIM_TEMP_LOGFILE` | — | Error log (displayed in frontend) |

## fnOS Deployment Path Mapping

```
/var/apps/<appname>/          ← fpk top-level files (cmd/ config/ wizard/ manifest ICON*.PNG *.sc)
/var/apps/<appname>/target    → /vol*/@appcenter/<appname>/  ← app.tgz extracted here
/var/apps/<appname>/var       → /vol*/@appdata/<appname>/    ← writable data
/var/apps/<appname>/etc       → /vol*/@appconf/<appname>/    ← config
/var/apps/<appname>/home      → /vol*/@apphome/<appname>/    ← home
/var/apps/<appname>/ui        → MUST be manually symlinked in service_postinst()!
```
