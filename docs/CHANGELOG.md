<!-- ================================================================= -->
<!-- Development By Angel Esquivel (Automation) [NEXUS-ONE 2026] -->
<!-- ================================================================= -->
<!-- NEXUS-ONE - Orquestador de una sola cadena de deploy para el ecosistema Nexus -->

# Changelog

| Campo | Contenido |
|---|---|
| Funcion | historial de versiones ejecutadas y capacidades verificadas (no es backlog) |
| Alcance | versiones del sistema con comportamiento verificado, en orden descendente |
| No cubre | backlog (`docs/PENDINGS.md`), pruebas (`docs/TESTING.md`) y evidencia fechada (`artifacts/reports/AAAAMM/`) |
| Se actualiza cuando | una version SemVer queda verificada; excedente de 150 lineas a `docs/history/CHANGELOG-AAAAMM.md` |

## [Unreleased]

## 2026-10-24

### Security
- Licenciamiento formalizado como **D3.generator** (decision dueno; skill
  `licensed-one`): matriz A,A,A,C,A,A + genera artefactos
- Hash chain en audit log del agente: `audit_log` ahora encadena cada
  registro (campo `prev` = hash del registro anterior, `hash` =
  SHA256 del payload; genesis inicial). Tampering historicamente
  detectable. Test de chain en `tests/test_agent.sh` (15/15)

### Changed
- README/PROMPT/FACT-SHEET: dimension D3.generator declarada
- Version 1.2.0 (deploy.conf)

## 2026-10-21

### Security
- Licencias: HMAC-SHA256 -> Ed25519 (openssl pkeyutl, sin librerias externas)
  nueva libreria `prod-agent/lib/license_tool.py` (keygen/issue/revoke/verify)
- Backup: reescrito a AES-256-CBC PBKDF2 (200000 iter), manifiesto JSON,
  checksum SHA256, retention N por proyecto, restore con validates path
  traversal y confirmacion (--yes en no-TTY)
- Agent sandbox: `templates/agent.sh` validate_command/validate_path
  sin `bash -c`, argv-only via shlex, deny commands sudo/env/xargs,
  deny interpreter -c/-e, find -delete/-exec, path boundary check
- Systemd: IPAddressAllow 0.0.0.0/0 eliminado (egress default deny,
  opt-in SYSTEMD_ALLOW_EGRESS); NoNewPrivileges, ProtectSystem=full,
  ProtectKernelTunables, ProtectControlGroups, CapabilityBoundingSet vacio
- rsync excludes: secretos (pem, key, p12, kdbx, .ssh, .aws, .kube, etc.)
  ya no se copian al harness generado
- prod-agent.sh: --restore deferred hasta despues del parse (dry-run ya
  no restaura), --license/--duration/--heartbeat con validacion de valores,
  --force + --update mutuamente excluyentes
- prod-agent.sh: --propagate-uninstall requiere --yes (fallback --dry-run lista)
- .env chmod 600 (permisos correctos)
- .gitignore: excluye keys/ y .backup.key

### Added
- Contrato de raiz: deploy.sh + deploy.conf + processes.conf
- nexus-suite: skeleton local con tests puente
- nexus CLI (nexus status/check/test-lab/scan/license/deploy) en
  ~/.local/bin/nexus (ya no usa rsync ni shell)

## 2026-07-04
- Self-contained harness architecture: ollama binary → `models/bin/ollama` (standalone .tar.zst/tgz download, no `curl | sudo bash`), models → `models/ollama/` via `OLLAMA_MODELS`; opencode → descarga directa de GitHub (`github.com/anomalyco/opencode/releases/latest/download/opencode-linux-<arch>.tar.gz`) a `models/bin/opencode`
- `start_ollama_local()`: lanza `models/bin/ollama serve` via `nohup` como `ag-<proyecto>`, sin systemd, espera respuesta hasta 30s
- `activate_agent()`: `PATH` incluye `$HARNESS_DIR/models/bin`, `OLLAMA_MODELS="$HARNESS_DIR/models/ollama/"` pasado al agente
- `setup_agent_user()`: `chown` condicional de `models/` si existe
- MAIN sequence: tras `install_runtime`, si es runtime ollama → `start_ollama_local` + `ollama pull $OLLAMA_MODEL` como agente
- API key vars (`CLAUDE_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`): usan `${VAR:-}` default expansion para evitar `unbound variable` con `set -u`
- `install_runtime()`: todas las operaciones de escritura usan `sudo` (mkdir, chmod) para compatibilidad con ownership mixto root/agent
- OpenCode self-contained: eliminada busqueda en sistema + symlink; reemplazado por descarga directa desde GitHub Releases a `models/bin/opencode` (mismo mecanismo que ollama). Tests actualizados.
- `docs/QUICKSTART.md`: expandida seccion 4 (deploy SCP/API/boot.sh/--runtime/verify) + nueva seccion 5 (usar agente, /help, /cost, /exit, tools, logs) + renumeracion.
- `docs/REMOTE_TESTING.md`: cross-ref QUICKSTART; OpenCode/Ollama actualizados a self-contained; Validacion Self-Contained checklist (7 checks).
- `AGENTS.md` MemPalace Standard: reducido a 2 tools (add_drawer + kg_add), eliminado diary_write.
- Validación remota 07-04 (.190): 5/5 runtimes (python3, opencode, ollama-tiny, claude, gemini) — todos PASS

## 2026-07-02
- Token HMAC licensing engine (Modelo B): `generator_create_license()` genera `.license.token` con HMAC-SHA256, sistema de verificacion con `license-verify.sh/.service/.timer`, y `checkin.sh` para heartbeat
- `generator_create_renew_script()`: renovacion offline con token incrustado — un solo archivo `renew.sh` que actualiza binding directamente sin internet ni heartbeat
- `prod-agent.sh`: nuevos flags `--license <nombre>`, `--duration <dias>` (default 180), `--heartbeat <url>` para configurar licenciamiento por harness
- `heartbeat/heartbeat-check.sh`: verificacion remota de licencia via SSH con flag `-h <host>` o prompt interactivo — reemplaza `server.py` (deprecado). No requiere Python ni servidor heartbeat. Conecta al VPS, detecta el harness y ejecuta `license-verify.sh` via sudo.
- Boot.sh headless deployment: flag `--non-interactive` para despliegue automatizado; auto-seleccion de runtime en no-TTY (ollama-14b > ollama-7b > opencode > none); flag `--runtime <name>` para override explicito
- Generator robustness: token activation usa variable de timestamp correcta; Python binding heredoc con aislamiento de variables runtime; JSON payload engine reescrito para comunicacion API confiable; sudo detection automatica con NOPASSWD fallback; kernel detection ahora se ejecuta en runtime en vez de generacion
- `docs/REMOTE-RENEWAL.md`: procedimiento de renovacion via `renew.sh` (un solo archivo, sin copiar multiples archivos al VPS)
- `docs/VALIDATION-PIPELINE.md`: documento de validacion con 7 tests y resultados
- Validacion completa en VPS remoto: 7/7 PASS — generacion, boot.sh, timer, verificacion remota SSH, renovacion offline, deteccion de expiracion, fingerprint mismatch

## 2026-07-01
- Licensing dimension assigned: D3 — Source Available (BSL + Commercial)
- D3.generator: subtype generator, each artifact inherits D3.child
- generator.sh: inyecta LICENSE.D3.child + AUTHORS + checkin.sh por harness
- prod-agent.sh: flag --license <client> para etiquetar harnesses
- Added scripts/license-fingerprint.sh + license-revoke.sh
- Added .gitignore excluye .fingerprint.json, .license.json, /opt/ag-*/
- Initial project scaffold for nexus-one

# CHANGELOG.md -- Historial de Versiones del Proyecto
# =================================================================
# Registro cronologico de cambios, mejoras y correcciones por version.
# =================================================================


## v<major> - Releases anteriores archivadas (2026-12)



## v<major> - Releases anteriores archivadas (2026-10)


<!-- End Development By Angel Esquivel (Automation) [NEXUS-ONE 2026] -->
