# cmd/service-setup Template

This is the most important app-specific file. It defines `SERVICE_COMMAND` and lifecycle hooks.

**The `service_postinst()` ui symlink is CRITICAL** — without it, the desktop icon won't work.

```bash
#!/bin/bash

LOG_FILE="${TRIM_PKGVAR}/${TRIM_APPNAME}.log"
PID_FILE="${TRIM_PKGVAR}/${TRIM_APPNAME}.pid"

APP_DIR="${TRIM_APPDEST}"
APP_DATA_DIR="${TRIM_PKGVAR}"

SERVICE_COMMAND="$APP_DIR/bin/{plugin-name}-server $APP_DATA_DIR"
SVC_BACKGROUND=y
SVC_WRITE_PID=y

PORT_SAVE="${TRIM_PKGVAR}/.port"

apply_port() {
    local port="$1"
    [ -z "$port" ] && return
    echo "${port}" > "$PORT_SAVE"
    install_log "Port saved: ${port}"
}

service_postinst() {
    mkdir -p "${TRIM_PKGVAR}" 2>/dev/null || true
    # CRITICAL: fnOS does NOT auto-extract ui/ to /var/apps/
    # Without this symlink, the desktop icon won't appear
    # and the app will open in a new browser tab instead of embedded window
    local APP_BASE="/var/apps/${TRIM_APPNAME}"
    if [ -d "${TRIM_APPDEST}/ui" ] && [ ! -e "${APP_BASE}/ui" ]; then
        ln -s "${TRIM_APPDEST}/ui" "${APP_BASE}/ui"
        install_log "Symlinked ui -> ${APP_BASE}/ui"
    fi
}

service_postupgrade() {
    if [ -f "$PORT_SAVE" ]; then
        install_log "Restored port: $(cat "$PORT_SAVE")"
    fi
    # Re-create symlink after upgrade
    local APP_BASE="/var/apps/${TRIM_APPNAME}"
    if [ -d "${TRIM_APPDEST}/ui" ] && [ ! -e "${APP_BASE}/ui" ]; then
        ln -s "${TRIM_APPDEST}/ui" "${APP_BASE}/ui"
    fi
}

service_postconfig() {
    if [ -n "${wizard_port:-}" ]; then
        apply_port "${wizard_port}"
    fi
}
```

## Available Lifecycle Hooks

Override any of these in service-setup (defined with empty defaults in shared/cmd/common):

| Hook | When |
|------|------|
| `validate_preinst` | Before install starts |
| `service_preinst` | Before install |
| `service_postinst` | After install (create dirs, symlinks) |
| `service_preuninst` | Before uninstall (kill processes) |
| `service_postuninst` | After uninstall (cleanup) |
| `validate_preupgrade` | Before upgrade starts |
| `service_preupgrade` | Before upgrade |
| `service_save` | Save state before upgrade |
| `service_restore` | Restore state after upgrade |
| `service_postupgrade` | After upgrade (migrations, symlinks) |
| `service_preconfig` | Before config change |
| `service_postconfig` | After config change (apply wizard vars) |
| `service_prestart` | Before daemon start |
| `service_poststop` | After daemon stop |
