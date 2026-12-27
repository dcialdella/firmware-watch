# Proyecto: monitor diario de firmwares y proyectos de radio

> Archivo local de referencia para cambios futuros. Contiene la configuración completa,
> todas las fuentes, el flujo diario, los comandos de despliegue y el código íntegro del script.
> Fecha de revisión: 27/12/2026 20:48 (hora Madrid).
> Última verificación: `0 novedades · 2 pendientes de actualizar · 3 sin cambios · 0 errores`, email enviado a `dcialdella@gmail.com`.
> Repo: `https://github.com/dcialdella/firmware-watch` (rama `main`).

## 1. Dónde corre y cómo se conecta

- **Servidor:** Linux `192.168.10.100` (`dcialdella.no-ip.com`), Ubuntu, Python `/usr/bin/python3` (3.14), zona `Europe/Madrid`, `cron` activo.
- **Acceso:** `root` con contraseña guardada en `~/.config/filezilla/sitemanager.xml` (entrada `<Host>192.168.10.100</Host>`, `<Pass encoding="base64">`). No poner la contraseña en este archivo ni en el chat. No hay `sshpass`; se usa `/usr/bin/expect` o `ssh` con clave.
- **Regla del usuario:** en el Mac **no se ejecuta nada** de forma programada; todo corre en el servidor Linux.

## 2. Ficheros en el servidor

| Ruta | Contenido |
|---|---|
| `/opt/firmware-watch/firmware_watch.py` | Script principal (stdlib, sin dependencias) |
| `/opt/firmware-watch/resumen_firmwares.txt` | Último resumen generado (siempre actual) |
| `/opt/firmware-watch/resumen_YYYY-MM-DD.txt` | Copia diaria (retención: últimos 30 días) |
| `/opt/firmware-watch/state.json` | `seen` (versiones y fingerprint detectadas), `last_report_date`, `last_email_date`, `unsent_reports` |
| `/opt/firmware-watch/cache.json` | Último resultado bueno por proyecto (fallback si falla una consulta) |
| `/opt/firmware-watch/watch.log` | Log de ejecuciones (se vacía si supera 200 KB) |
| `/opt/firmware-watch/cron.log` | Salida de cron (errores de envío/Python) |
| `/opt/firmware-watch/.firmware-watch.lock` | `flock` para evitar ejecuciones solapadas |
| `/opt/ia-prices/gmail.json` | Credenciales OAuth2 de Gmail (`client_id`, `client_secret`, `refresh_token`, `from`, `to`); permisos 600; scope `https://mail.google.com/` |

**Correo:** `smtp.gmail.com:587` + STARTTLS + `AUTH XOAUTH2` con el refresh token de `/opt/ia-prices/gmail.json`. Destino `dcialdella@gmail.com`. No hace falta contraseña de aplicación; hay fallback a `config.env` (`GMAIL_USER`, `GMAIL_APP_PASSWORD`, `TO_EMAIL`) si desapareciera `gmail.json`.

## 3. Cron (Europe/Madrid)

```
CRON_TZ=Europe/Madrid
0 8 * * * /usr/bin/python3 /opt/firmware-watch/firmware_watch.py >> /opt/firmware-watch/cron.log 2>&1 # firmware-watch
15 9 * * * /usr/bin/python3 /opt/firmware-watch/firmware_watch.py --retry-today >> /opt/firmware-watch/cron.log 2>&1 # firmware-watch-retry
```

- 08:00: consulta completa, guarda resumen local y envía email (siempre, haya o no novedades).
- 09:15: si el correo de las 08:00 falló, reenvía el resumen ya guardado sin repetir consultas.
- Otra entrada existente en el crontab (no tocar): `*/4 * * * * /root/ia-pota-simple/run_fetch.sh >> /root/ia-pota-simple/run.log 2>&1`.

## 4. Versiones instaladas de referencia (confirmadas por el usuario)

| Proyecto | Equipo / software | Versión instalada |
|---|---|---|
| FT-710 Mod (SQ9PD) | Yaesu FT-710 | V3.2 |
| Open UV-5R Mini | Baofeng GT Mini 5R V1.7 (hardware V1.7) | 1.0.26 |
| NanoVNA-DipStick (H4) | NanoVNA-H4 | DT-2.01 |
| FT-891 Open Firmware (N1RWJ) | Yaesu FT-891 | Firmware oficial Yaesu (stock) |
| Nexus / Ham Radio Tools | Windows/macOS/Linux/RPi | 1.26.4 |

## 5. Fuentes y lógica de detección

### FT-710 — SQ9PD
- Web: `https://sq9pd.pl/ft-710` (User-Agent del script; `Mozilla/5.0` devuelve 403 por `robots.txt`).
- JSON de build: `https://sq9pd.pl/api/build/ft-710` → `{"site": "...", "model": "ft-710", "build": "..."}` (`Cache-Control: no-store`).
- Versión: `<title>FT-710 Mod V3.2 — SQ9PD</title>`.
- Fecha: `<span class="rel">Mod V3.2 · 2026-12-17</span>` (navegación, ~offset 7300 del HTML).
- Changelog: solo `id="s-log"` hasta `<details class="old">` (excluye historial `V1–V3.1`).
- Fingerprint: `Site version: <site> · FT-710: <build>` (detecta cambios sin bump de versión). No usar `/api/build` sin `/ft-710`: solo devuelve `site` y marca `stale`.

### Open UV-5R Mini — MegaTheLEGEND
- Web: `https://megathelegend.github.io/Open-UV5R-Mini/flash.html`.
- Índice: `https://megathelegend.github.io/Open-UV5R-Mini/versions/index.json` → `releases[0].tag`, `date`, `subject`; `commits[].fw`.
- `https://megathelegend.github.io/Open-UV5R-Mini/meta.json` → `build` (es el HEAD del flasher web, **no** la versión instalada).
- Notas: `https://api.github.com/repos/MegaTheLEGEND/Open-UV5R-Mini/releases?per_page=12`, filtrando `prerelease==false`, `draft==false`, tag `^v1\.0\.\d+$`.
- `input[name=hw][value=17]` indica soporte de hardware V1.7 (`value=other` es V1.0 experimental); el firmware es común.
- Estado actual: estable `v1.0.27` (25/12/2026 en index, 26/12 en GitHub) > instalada 1.0.26.

### NanoVNA-DipStick — HamRadioDude (H4)
- API: `https://api.github.com/repos/HamRadioDude/NanoVNA-DipStick/releases?per_page=100` (o `/releases/latest`).
- Filtro de estable H4: `prerelease==false`, `draft==false`, tag `^DT-\d+(\.\d+)*$` **y** asset `NanoVNA-H4_DipStick-DT-*` (excluye H4_PLUS, Lite, LiteVNA64, DeepVNA, etc.). Ordenar por versión numérica, no por fecha.
- Prereleases de interés (`h4plus-*`, `DT-*-test|debug`) se muestran solo como `Prerelease/test` en Detalle, nunca como actualización.
- `/tags` y `/commits` no son fiables (muchos tags de test/debug).
- Estado actual: `DT-2.01` (20/12/2026) = instalada; test `h4plus-2.01-test1` (23/12, H4 PLUS, no para H4 normal).

### FT-891 Open Firmware — N1RWJ
- `https://ft891.n1rwj.com/firmware.xml` (Atom, 23 entradas; categorías `firmware`, `critical`).
- `https://ft891.n1rwj.com/changelog.xml` (Atom, 40 entradas; `firmware`, `install`, `site`, `simulator`, `presets`, `manual`, `critical`).
- `https://ft891.n1rwj.com/changelog_index.json` (158 entradas, `repoVersions`, `bundledPatches` con SHA-256, `latestDate`) — no usado aún, útil para detectar drift sin nueva Distribution.
- `https://ft891.n1rwj.com/vendor/891flash/meta.json` → `ref` del instalador (se muestra en Detalle).
- En `/flash.html`: `meta[name=ft891-firmware-distribution]` = 22, `meta[name=ft891-site-build]` (SHA).
- Feed sin paginación ni caducidad (`max-age=600`, ETag/Last-Modified).
- Aviso importante en `flash.html`: los mods con DSP 02-05 / CS4270 **no** deben flasharse en radios de fábrica V02-06 o V02-08.
- El usuario quiere ver **todas las versiones nuevas** que salen cada semana, con mejoras y mods implementados:
  - `new_releases`: todas las `Distribution N` posteriores a la última vista, en orden ascendente, con mejoras, mods y código de build.
  - Bloque permanente: últimas 6 distribuciones (las 3 primeras con detalle y las otras 3 en una línea con mods), avisos `critical` deduplicados y cambios de web/simulador/instalador de los últimos 7 días.
- Estado actual: `Dist 22` (27/12/2026); aviso crítico en Dist 19 (CESSB TX Freeze & DVS Upload DSP).

### Nexus — Ham Radio Tools / kd9taw
- API: `https://api.github.com/repos/kd9taw/Nexus/releases?per_page=30`.
- Estable: `prerelease==false`, `draft==false`, tag `^v\d+\.\d+\.\d+$`; validable con JSON-LD `softwareVersion` de `https://hamradiotools.io/` y `/whats-new/<version>/`.
- Beta: `prerelease==true` (canal separado; nunca se presenta como actualización de la estable).
- `latest.json` de los assets tiene notas genéricas; `/whats-new/` y `/beta/` tienen las notas legibles.
- Estado actual: estable `1.26.4` (23/12) = instalada; beta `1.27.0-beta.1` (26/12).

## 6. Flujo diario y mejoras implementadas (revisión 27/12/2026)

1. `flock` no bloqueante: aborta si otra instancia está corriendo.
2. Descarga con timeout 25 s y 2 reintentos con backoff por fuente.
3. Comparación de versiones numérica corregida (`1.0.9 < 1.0.10`; pre-release nunca supera a estable).
4. Si una fuente falla: se carga `cache.json`, se muestra el proyecto con `[ERROR DE CONSULTA]` y aviso de la fecha de los datos guardados, y **no** se marca como novedad (informe siempre de los 5 proyectos).
5. Estados separados: `NUEVO` (cambió upstream respecto al informe anterior), `PENDIENTE DE ACTUALIZAR` (upstream > instalada), `SIN CAMBIOS`, `ERROR DE CONSULTA`. Cabecera con resumen numérico.
6. Filtros estrictos de estable/prerelease/asset por fuente (ver §5) y fechas reales (FT-710, FT-891 ventana de 7 días).
7. `state.json` y `cache.json` se escriben de forma atómica (`.tmp` + `os.replace`); retención de 30 copias diarias.
8. Envío de email con 3 intentos (5 s y 10 s entre ellos). Si falla: `unsent_reports` guarda la copia del día y el cron de las 09:15 reenvía; si también falla, el informe del día anterior se adjunta al siguiente correo con un aviso.
9. `log()` registra cada proyecto y el resultado; `cron.log` captura errores de Python.

## 7. Comandos útiles en el servidor

```bash
# Ver estado y cron
crontab -l
tail -30 /opt/firmware-watch/watch.log
tail -30 /opt/firmware-watch/cron.log
cat /opt/firmware-watch/state.json
cat /opt/firmware-watch/resumen_firmwares.txt

# Ejecutar sin enviar correo (prueba de cambios)
/usr/bin/python3 /opt/firmware-watch/firmware_watch.py --no-email

# Forzar reenvío del informe de hoy (si last_email_date != hoy)
/usr/bin/python3 /opt/firmware-watch/firmware_watch.py --retry-today

# Verificar sintaxis tras editar
python3 -m py_compile /opt/firmware-watch/firmware_watch.py
```

**Despliegue desde este Mac:** copiar `firmware_watch.py` (misma carpeta que este archivo) a
`/opt/firmware-watch/firmware_watch.py` por SSH (`root@192.168.10.100`) con la credencial de FileZilla,
`chmod 755`, `python3 -m py_compile` y una prueba `--no-email`. El archivo local `firmware_watch.py`
es la copia canónica; este documento incluye además el código íntegro para referencia.
Tras cualquier cambio local: actualizar `resumen_firmwares.txt` desde el servidor, sincronizar el bloque
de código de este documento y hacer `git add && git commit && git push` (ver §9).

## 8. Historial

- 27/12/2026: creación del monitor (5 fuentes), OAuth2 Gmail del servidor, cron 08:00 Madrid.
- 27/12/2026: ampliación de FT-891 (últimas distribuciones, mejoras, mods, avisos críticos, cambios de web).
- 27/12/2026: auditoría y refuerzo (reintentos, caché, lock, estados, reenvío 09:15, filtros de fuente, fecha FT-710).
- 27/12/2026 20:48: verificación completa en el servidor con envío de correo; creación del repo
  `dcialdella/firmware-watch` y commit inicial `23d01c8` con script, documento y último resumen.

## 9. Repositorio Git

- **Remoto:** `origin = https://github.com/dcialdella/firmware-watch.git` (público, rama `main`).
- **Ficheros versionados:** `.gitignore`, `firmware_watch.py`, `PROYECTO_FIRMWARE_WATCH.md`, `resumen_firmwares.txt` (espejo del último informe generado en el servidor).
- **No versionar:** `state.json`, `cache.json`, `watch.log`, `cron.log`, `gmail.json` ni credenciales; `__pycache__/` está en `.gitignore`.
- **Flujo tras cambios:** `git add ... && git commit -m "..." && git push` (autenticación con `gh` / keychain, cuenta `dcialdella`).

---

# Código completo de `/opt/firmware-watch/firmware_watch.py`

```python
#!/usr/bin/env python3
"""Daily firmware/news watcher for five amateur radio projects.

Instalado en el servidor Linux 192.168.10.100 (/opt/firmware-watch), ejecutado por cron
a las 08:00 Europe/Madrid. Envía el correo usando las credenciales OAuth2 de Gmail
de /opt/ia-prices/gmail.json (XOAUTH2 sobre smtp.gmail.com:587), o alternativamente
una contraseña de aplicación en config.env.

Usage:
    python3 firmware_watch.py             # consulta, guarda informe local y envía email
    python3 firmware_watch.py --no-email  # solo informe local
    python3 firmware_watch.py --dry-run   # imprime informe, sin email ni estado
"""

from __future__ import annotations

import argparse
import base64
import datetime as dt
import fcntl
import html
import json
import os
import re
import smtplib
import sys
import time
import urllib.error
import urllib.parse
import urllib.request
from email.message import EmailMessage
from email.utils import formatdate
from pathlib import Path

CONFIG_DIR = Path(os.environ.get("FW_WATCH_DIR", "/opt/firmware-watch"))
CONFIG_FILE = CONFIG_DIR / "config.env"
GMAIL_JSON = Path("/opt/ia-prices/gmail.json")
STATE_FILE = CONFIG_DIR / "state.json"
CACHE_FILE = CONFIG_DIR / "cache.json"
LOG_FILE = CONFIG_DIR / "watch.log"
REPORT_FILE = CONFIG_DIR / "resumen_firmwares.txt"
LOCK_FILE = CONFIG_DIR / ".firmware-watch.lock"
UA = "opencode-firmware-watch/1.0 (+radio firmware monitoring)"
MADRID = dt.timezone(dt.timedelta(hours=1))  # default; accurate zone via zoneinfo below
try:
    from zoneinfo import ZoneInfo

    MADRID = ZoneInfo("Europe/Madrid")
except Exception:
    pass

PROJECTS = [
    {
        "key": "ft710",
        "name": "FT-710 Mod (SQ9PD)",
        "radio": "Yaesu FT-710",
        "installed": "V3.2",
        "url": "https://sq9pd.pl/ft-710?lang=es",
        "source": "https://sq9pd.pl/ft-710",
    },
    {
        "key": "uv5r",
        "name": "Open UV-5R Mini",
        "radio": "Baofeng GT Mini 5R V1.7 (hardware V1.7)",
        "installed": "1.0.26",
        "url": "https://megathelegend.github.io/Open-UV5R-Mini/flash.html",
        "source": "https://megathelegend.github.io/Open-UV5R-Mini/versions/index.json",
    },
    {
        "key": "dipstick",
        "name": "NanoVNA-DipStick (H4)",
        "radio": "NanoVNA-H4",
        "installed": "DT-2.01",
        "url": "https://github.com/HamRadioDude/NanoVNA-DipStick/releases",
        "source": "https://api.github.com/repos/HamRadioDude/NanoVNA-DipStick/releases?per_page=100",
    },
    {
        "key": "ft891",
        "name": "FT-891 Open Firmware (N1RWJ)",
        "radio": "Yaesu FT-891",
        "installed": "Firmware oficial Yaesu (stock)",
        "url": "https://ft891.n1rwj.com/flash.html",
        "source": "https://ft891.n1rwj.com/firmware.xml",
    },
    {
        "key": "nexus",
        "name": "Nexus / Ham Radio Tools",
        "radio": "Software (Windows/macOS/Linux/RPi)",
        "installed": "1.26.4",
        "url": "https://hamradiotools.io/",
        "source": "https://api.github.com/repos/kd9taw/Nexus/releases?per_page=15",
    },
]


def log(msg: str) -> None:
    CONFIG_DIR.mkdir(parents=True, exist_ok=True)
    line = f"{dt.datetime.now(MADRID).isoformat(timespec='seconds')} {msg}"
    print(line, file=sys.stderr)
    try:
        if LOG_FILE.exists() and LOG_FILE.stat().st_size > 200_000:
            LOG_FILE.write_text("", encoding="utf-8")
        with LOG_FILE.open("a", encoding="utf-8") as f:
            f.write(line + "\n")
    except OSError:
        pass


def fetch(url: str, timeout: int = 25, retries: int = 2) -> str:
    last_err = None
    for attempt in range(retries + 1):
        try:
            req = urllib.request.Request(url, headers={"User-Agent": UA, "Accept": "*/*"})
            with urllib.request.urlopen(req, timeout=timeout) as resp:
                return resp.read().decode("utf-8", "replace")
        except Exception as e:
            last_err = e
            if attempt < retries:
                time.sleep(3 * (attempt + 1))
    raise last_err


def fetch_json(url: str):
    return json.loads(fetch(url))


def strip_html(text: str) -> str:
    text = re.sub(r"<(script|style).*?</\1>", " ", text, flags=re.I | re.S)
    text = re.sub(r"<br\s*/?>|</(p|li|h\d|div|tr)>", "\n", text, flags=re.I)
    text = re.sub(r"<[^>]+>", " ", text)
    text = html.unescape(text)
    text = re.sub(r"[ \t\xa0]+", " ", text)
    text = re.sub(r"\n\s*\n+", "\n", text)
    return text.strip()


def bullets(text: str, limit: int = 6, max_chars: int = 900) -> list[str]:
    out: list[str] = []
    for line in strip_html(text).splitlines():
        line = re.sub(r"^\s*[-*•]\s*", "", line).strip()
        line = re.sub(r"\[([^\]]+)\]\(([^)]+)\)", r"\1 (\2)", line)
        line = line.replace("**", "").replace("`", "")
        if len(line) < 25:
            continue
        out.append(line)
        if len(out) >= limit:
            break
    result = "\n".join(out)
    if len(result) > max_chars:
        result = result[:max_chars].rsplit(" ", 1)[0].rstrip(" ,;:") + "…"
    return result.splitlines()


def ver_tuple(v: str) -> tuple[int, ...]:
    v = v.strip().lstrip("vV").split("-", 1)[0].split("+", 1)[0]
    nums = re.findall(r"\d+", v)
    return tuple(int(n) for n in nums) if nums else (0,)


def ver_gt(a: str, b: str) -> bool:
    """Compara versiones numéricas; una pre-release (beta/test) no supera a la estable."""
    a_pre = "-" in a or "beta" in a.lower() or "test" in a.lower()
    b_pre = "-" in b or "beta" in b.lower() or "test" in b.lower()
    ta, tb = ver_tuple(a), ver_tuple(b)
    if ta == tb and a_pre != b_pre:
        return not a_pre  # estable > beta con el mismo número
    return ta > tb


def check_ft710() -> dict:
    page = fetch("https://sq9pd.pl/ft-710")
    m = re.search(r"FT-710\s+Mod\s+V([0-9.]+)", page, re.I)
    version = "V" + m.group(1) if m else "desconocida"
    build = ""
    bm = re.search(r'<p class="build">(.*?)</p>', page, re.S)
    if bm:
        build = strip_html(bm.group(1))
    date = ""
    for rel in re.findall(r'<span class="rel">(.*?)</span>', page, re.S):
        dm = re.search(r"Mod\s+" + re.escape(version) + r"\s*[·|]\s*(\d{4}-\d{2}-\d{2})", strip_html(rel), re.I)
        if dm:
            date = dm.group(1)
            break
    notes = ""
    i = page.find('id="s-log"')
    if i >= 0:
        j = page.find("</section>", i)
        end = min(x for x in (page.find('<details class="old"', i), j, i + 6000) if x > i)
        notes = "\n".join(bullets(page[i:end], limit=6, max_chars=900))
    api_build = ""
    try:
        b = fetch_json("https://sq9pd.pl/api/build/ft-710")
        api_build = f"Site version: {b.get('site','?')} · FT-710: {b.get('build','?')}"
    except Exception:
        pass
    return {
        "latest": version,
        "date": date,
        "notes": notes,
        "fingerprint": api_build or build or version,
        "extra": api_build or build,
    }


def check_uv5r(installed: str) -> dict:
    index = fetch_json("https://megathelegend.github.io/Open-UV5R-Mini/versions/index.json")
    releases = index.get("releases") or []
    latest = releases[0].get("tag", "") if releases else ""
    notes = []
    if latest:
        gh = fetch_json(
            "https://api.github.com/repos/MegaTheLEGEND/Open-UV5R-Mini/releases?per_page=12"
        )
        stable_gh = [
            r
            for r in gh
            if not r.get("prerelease")
            and not r.get("draft")
            and re.fullmatch(r"v1\.0\.\d+", r.get("tag_name", ""))
        ]
        for rel in stable_gh:
            tag = rel.get("tag_name", "").lstrip("v")
            if ver_gt(tag, installed) or tag == latest.lstrip("v"):
                body = rel.get("body") or ""
                notes.append(f"{rel.get('tag_name')} ({rel.get('published_at','')[:10]}):")
                notes += bullets(body, limit=3, max_chars=500)
        if not notes:
            notes = bullets(releases[0].get("subject", ""), limit=3, max_chars=300)
    meta = {}
    try:
        meta = fetch_json("https://megathelegend.github.io/Open-UV5R-Mini/meta.json")
    except Exception:
        pass
    site_build = str(meta.get("build", "")) if meta else ""
    return {
        "latest": latest.lstrip("v") if latest else "desconocida",
        "date": releases[0].get("date", "") if releases else "",
        "notes": "\n".join(notes)[:1400],
        "fingerprint": latest,
        "extra": "build del sitio (HEAD flasher): " + site_build if site_build else "",
    }


def check_dipstick(installed: str) -> dict:
    rels = fetch_json(
        "https://api.github.com/repos/HamRadioDude/NanoVNA-DipStick/releases?per_page=100"
    )
    def has_h4_asset(rel: dict) -> bool:
        return any(
            re.search(r"NanoVNA-H4_DipStick-DT-", a.get("name", ""), re.I)
            for a in rel.get("assets", [])
        )

    stable = [
        r
        for r in rels
        if not r.get("prerelease")
        and not r.get("draft")
        and re.fullmatch(r"DT-\d+(?:\.\d+)*", r.get("tag_name", ""))
        and has_h4_asset(r)
    ]
    stable.sort(key=lambda r: ver_tuple(r.get("tag_name", "")), reverse=True)
    latest = stable[0] if stable else {}
    latest_tag = latest.get("tag_name", "desconocida")
    notes = []
    for rel in stable[:8]:
        tag = rel.get("tag_name", "")
        if ver_gt(tag.replace("DT-", ""), installed.replace("DT-", "")):
            notes.append(f"{tag} ({rel.get('published_at','')[:10]}): {rel.get('name','')}")
            notes += bullets(rel.get("body") or "", limit=3, max_chars=450)
    extra = []
    prereleases = sorted(
        (
            r
            for r in rels
            if r.get("prerelease")
            and (re.search(r"h4plus", r.get("tag_name", ""), re.I)
                 or re.search(r"^DT-\d.*(test|debug)", r.get("tag_name", ""), re.I))
        ),
        key=lambda r: r.get("published_at", ""),
        reverse=True,
    )
    for r in prereleases[:2]:
        extra.append(
            f"Prerelease/test: {r['tag_name']} · {r.get('name','')} · {r.get('published_at','')[:10]}"
        )
    return {
        "latest": latest_tag,
        "date": latest.get("published_at", "")[:10],
        "notes": "\n".join(notes)[:1400],
        "fingerprint": latest_tag,
        "extra": " | ".join(extra),
    }


def atom_entries(xml: str) -> list[dict]:
    entries = re.findall(r"<entry>(.*?)</entry>", xml, re.S)
    out = []
    for e in entries:
        def field(tag: str) -> str:
            m = re.search(rf"<{tag}[^>]*>(.*?)</{tag}>", e, re.S)
            return html.unescape(m.group(1)).strip() if m else ""

        lm = re.search(r'<link[^>]*href="([^"]+)"[^>]*rel="alternate"', e)
        cm = re.search(r'<category[^>]*term="([^"]+)"', e)
        out.append(
            {
                "title": field("title"),
                "published": field("published"),
                "summary": field("summary"),
                "content": field("content"),
                "link": lm.group(1) if lm else "",
                "category": cm.group(1) if cm else "",
            }
        )
    return out


def ft891_dist_details(entry: dict) -> dict:
    title = entry.get("title", "")
    dm = re.search(r"Distribution\s+(\d+)", title, re.I)
    dist = int(dm.group(1)) if dm else 0
    content = entry.get("content") or entry.get("summary") or ""
    plain = strip_html(content)
    short = title.split(":", 1)[1].strip() if ":" in title else title
    raw_mods = re.findall(r"\b([a-z][a-z0-9-]{2,30})\s+(\d+\.\d+\.\d+)\b", plain)
    mods = list(dict.fromkeys((n, v) for n, v in raw_mods if "-" in n or n == "cessb"))
    codes = list(dict.fromkeys(re.findall(r"\b([0-9A-Z]{10})\b", plain)))
    highlights = []
    for line in plain.splitlines():
        line = re.sub(r"\s+", " ", line).strip()
        if re.match(r"^(Changed|Added|Fixed|New|Removed|Critical):", line, re.I):
            sentence = re.sub(r"\s*\[[^\]]+\]\s*$", "", line).strip()
            cut = sentence.find(" — ")
            if cut > 140:
                sentence = sentence[:cut].strip()
            if len(sentence) > 260:
                sentence = sentence[:260].rsplit(" ", 1)[0].rstrip(" ,;:") + "…"
            highlights.append(sentence)
            if len(highlights) >= 3:
                break
    if not highlights:
        highlights = bullets(content, limit=3, max_chars=600)
    return {
        "dist": dist,
        "date": entry.get("published", "")[:10],
        "title": title,
        "short": short[:150],
        "mods": ", ".join(f"{n} {v}" for n, v in mods[:10]),
        "codes": ", ".join(codes[:3]),
        "highlights": highlights,
        "link": entry.get("link", ""),
    }


def check_ft891(state: dict) -> dict:
    xml = fetch("https://ft891.n1rwj.com/firmware.xml")
    entries = atom_entries(xml)
    dists = [e for e in entries if re.search(r"Distribution\s+\d+", e.get("title", ""), re.I)]
    details = [ft891_dist_details(e) for e in dists[:15]]
    top = details[0]
    dist = top["dist"]

    try:
        changelog = atom_entries(fetch("https://ft891.n1rwj.com/changelog.xml"))
        cutoff = (dt.datetime.now(MADRID) - dt.timedelta(days=7)).strftime("%Y-%m-%d")
        site_updates = [
            f"{e['published'][:10]} [{e['category']}] {html.unescape(e['title'])[:110]}"
            for e in changelog
            if e.get("category")
            and e["category"] != "firmware"
            and e.get("published", "")[:10] >= cutoff
        ][:4]
        critical = list(dict.fromkeys(
            f"{e['published'][:10]} CRÍTICO: {html.unescape(e['title'])[:130]}"
            for e in (entries + changelog)
            if e.get("category") == "critical" or "[Critical fix]" in e.get("title", "")
        ))[:2]
    except Exception:
        site_updates, critical = [], []

    installer_ref = ""
    try:
        meta = fetch_json("https://ft891.n1rwj.com/vendor/891flash/meta.json")
        installer_ref = str(meta.get("ref", ""))[:40]
    except Exception:
        pass

    prev_dist = (state.get("seen", {}).get("ft891") or {}).get("dist")
    if prev_dist is not None:
        new_releases = [d for d in details if d["dist"] > prev_dist]
        new_releases.sort(key=lambda d: d["dist"])
    else:
        new_releases = [top]

    notes = [top["title"]]
    notes += top["highlights"][:4]
    if top["mods"]:
        notes.append("Mods implementados: " + top["mods"])

    return {
        "latest": f"Dist {dist}" if dist else "desconocida",
        "dist": dist,
        "date": top["date"],
        "notes": "\n".join(notes)[:1800],
        "new_releases": new_releases,
        "versions": details[:6],
        "site_updates": site_updates,
        "critical": critical,
        "fingerprint": f"Dist {dist}",
        "extra": "enlace: https://ft891.n1rwj.com/changelog.html"
        + (f"#{('dist-' + str(dist))}" if dist else "")
        + (f" · instalador ref {installer_ref}" if installer_ref else ""),
    }


def check_nexus(installed: str) -> dict:
    rels = fetch_json("https://api.github.com/repos/kd9taw/Nexus/releases?per_page=30")
    stable = next(
        (
            r
            for r in rels
            if not r.get("prerelease")
            and not r.get("draft")
            and re.fullmatch(r"v\d+\.\d+\.\d+", r.get("tag_name", ""))
        ),
        None,
    )
    beta = next((r for r in rels if r.get("prerelease") and not r.get("draft")), None)
    latest = (stable or {}).get("tag_name", "desconocida").lstrip("v")
    beta_tag = (beta or {}).get("tag_name", "").lstrip("v")
    notes = []
    if stable and ver_gt(latest, installed):
        notes.append(f"Estable {stable['tag_name']} ({stable.get('published_at','')[:10]})")
        notes += bullets(stable.get("body") or "", limit=4, max_chars=600)
    if beta:
        notes.append(
            f"Beta disponible: {beta['tag_name']} ({beta.get('published_at','')[:10]}) — {beta.get('name','')}"
        )
        notes += bullets(beta.get("body") or "", limit=2, max_chars=350)
    try:
        site = fetch("https://hamradiotools.io/")
        sm = re.search(r'"softwareVersion"\s*:\s*"([0-9][0-9.]*)"', site, re.I)
        if not sm:
            sm = re.search(r"Download Nexus\s+([0-9][0-9.]*)", site, re.I)
        site_ver = sm.group(1) if sm else ""
    except Exception:
        site_ver = ""
    return {
        "latest": latest,
        "date": (stable or {}).get("published_at", "")[:10],
        "notes": "\n".join(notes)[:1400] or "Sin cambios respecto a tu versión.",
        "fingerprint": latest + "|" + beta_tag,
        "headline": latest + (f" (estable) · beta {beta_tag}" if beta_tag else ""),
        "first_run_highlight": bool(beta_tag),
        "extra": (f"beta: {beta_tag} · " if beta_tag else "")
        + ("web oficial muestra " + site_ver if site_ver else ""),
    }


CHECKERS = {
    "ft710": lambda state, p: check_ft710(),
    "uv5r": lambda state, p: check_uv5r(p["installed"]),
    "dipstick": lambda state, p: check_dipstick(p["installed"]),
    "ft891": lambda state, p: check_ft891(state),
    "nexus": lambda state, p: check_nexus(p["installed"]),
}


def load_config() -> dict:
    cfg = {}
    if CONFIG_FILE.exists():
        for line in CONFIG_FILE.read_text(encoding="utf-8").splitlines():
            line = line.strip()
            if not line or line.startswith("#") or "=" not in line:
                continue
            k, v = line.split("=", 1)
            cfg[k.strip()] = v.strip().strip('"').strip("'")
    cfg.setdefault("GMAIL_USER", "dcialdella@gmail.com")
    cfg.setdefault("TO_EMAIL", "dcialdella@gmail.com")
    return cfg


def gmail_oauth_token(creds: dict) -> str:
    payload = urllib.parse.urlencode(
        {
            "client_id": creds["client_id"],
            "client_secret": creds["client_secret"],
            "refresh_token": creds["refresh_token"],
            "grant_type": "refresh_token",
        }
    ).encode()
    req = urllib.request.Request(
        "https://oauth2.googleapis.com/token",
        data=payload,
        headers={"Content-Type": "application/x-www-form-urlencoded"},
    )
    with urllib.request.urlopen(req, timeout=30) as resp:
        return json.load(resp)["access_token"]


def send_email(cfg: dict, subject: str, body: str) -> None:
    msg = EmailMessage()
    msg["Date"] = formatdate(localtime=True)
    msg["Subject"] = subject
    msg.set_content(body, charset="utf-8")
    last_err = None
    for attempt in range(3):
        try:
            with smtplib.SMTP("smtp.gmail.com", 587, timeout=30) as smtp:
                smtp.ehlo()
                smtp.starttls()
                smtp.ehlo()
                if GMAIL_JSON.exists():
                    creds = json.loads(GMAIL_JSON.read_text(encoding="utf-8"))
                    user, to = creds["from"], creds["to"]
                    access = gmail_oauth_token(creds)
                    auth = f"user={user}\x01auth=Bearer {access}\x01\x01"
                    code, resp = smtp.docmd("AUTH", "XOAUTH2 " + base64.b64encode(auth.encode()).decode())
                    if code != 235:
                        raise RuntimeError(f"SMTP AUTH XOAUTH2 {code}: {resp}")
                    msg["From"] = user
                    msg["To"] = to
                    smtp.send_message(msg)
                else:
                    user = cfg.get("GMAIL_USER", "")
                    password = cfg.get("GMAIL_APP_PASSWORD", "")
                    to = cfg.get("TO_EMAIL", "")
                    if not (user and password and to):
                        raise RuntimeError("Sin credenciales Gmail: falta /opt/ia-prices/gmail.json o config.env")
                    msg["From"] = user
                    msg["To"] = to
                    smtp.login(user, password)
                    smtp.send_message(msg)
            return
        except Exception as e:
            last_err = e
            if attempt < 2:
                time.sleep(5 * (attempt + 1))
    raise last_err


def load_json(path: Path, default):
    try:
        return json.loads(path.read_text(encoding="utf-8"))
    except Exception:
        return default


def save_json(path: Path, obj) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    tmp = path.with_suffix(path.suffix + ".tmp")
    tmp.write_text(json.dumps(obj, indent=2, ensure_ascii=False), encoding="utf-8")
    os.replace(tmp, path)


def build_report(now: dt.datetime, results: list, errors: list, new_items: list) -> str:
    counts = {"NUEVO": 0, "PENDIENTE DE ACTUALIZAR": 0, "SIN CAMBIOS": 0, "ERROR DE CONSULTA": 0}
    for _, r in results:
        counts[r["status"]] = counts.get(r["status"], 0) + 1
    summary = (
        f"Resumen: {counts['NUEVO']} novedades · "
        f"{counts['PENDIENTE DE ACTUALIZAR']} pendientes de actualizar · "
        f"{counts['SIN CAMBIOS']} sin cambios · "
        f"{counts['ERROR DE CONSULTA']} errores de consulta"
    )

    lines = []
    lines.append(f"RESUMEN DIARIO DE FIRMWARES Y PROYECTOS · {now.strftime('%d/%m/%Y %H:%M')} (Madrid)")
    lines.append("=" * 78)
    lines.append(summary)
    if errors:
        lines.append("")
        lines.append("ERRORES DE CONSULTA (se muestran los últimos datos guardados):")
        for e in errors:
            lines.append("  - " + e)
    lines.append("")
    if new_items:
        lines.append("NOVEDADES DETECTADAS")
        lines.append("-" * 78)
        for p, r in new_items:
            if r.get("new_releases"):
                for d in r["new_releases"]:
                    lines.append(f"* {p['name']}: Dist {d['dist']} ({d['date']}) — {d['short']}")
                    for h in d["highlights"][:3]:
                        lines.append("    " + h)
                    if d["mods"]:
                        lines.append("    Mods: " + d["mods"])
                    if d["codes"]:
                        lines.append("    Código de build: " + d["codes"])
                    if d["link"]:
                        lines.append("    " + d["link"])
            else:
                lines.append(
                    f"* {p['name']}: {r.get('headline', r['latest'])}"
                    + (f" ({r['date']})" if r["date"] else "")
                )
                if r["notes"]:
                    for n in r["notes"].splitlines()[:4]:
                        lines.append("    " + n)
        lines.append("")
    else:
        lines.append("Sin versiones nuevas respecto al último informe.")
        lines.append("")

    lines.append("ESTADO DE LOS 5 PROYECTOS")
    lines.append("-" * 78)
    for p, r in results:
        lines.append("")
        lines.append(f"[{r['status']}] {p['name']}")
        lines.append(f"  Equipo / software : {p['radio']}")
        lines.append(f"  Tienes instalado  : {p['installed']}")
        lines.append(f"  Última disponible : {r['latest']}" + (f" ({r['date']})" if r["date"] else ""))
        if r.get("extra"):
            lines.append(f"  Detalle           : {r['extra']}")
        lines.append(f"  Web               : {p['url']}")
        if r.get("cached_at"):
            lines.append(f"  Aviso             : consulta fallida hoy; datos de {r['cached_at'][:10]}")
        if r.get("critical"):
            lines.append("  ⚠ AVISOS CRÍTICOS:")
            for c in r["critical"]:
                lines.append("    " + c)
        if r["notes"] and (r["is_new"] or r.get("first_run_highlight")) and p["key"] != "ft891":
            lines.append("  Novedades:")
            for n in r["notes"].splitlines()[:7]:
                lines.append("    " + n)
        elif p["key"] == "ft891":
            lines.append("  Últimas versiones publicadas (mejoras y mods implementados):")
            for idx, d in enumerate(r.get("versions", [])):
                lines.append(f"    Dist {d['dist']} ({d['date']}): {d['short']}")
                if idx < 3:
                    for h in d["highlights"][:2]:
                        lines.append("      - " + h)
                    meta = []
                    if d["mods"]:
                        meta.append("mods: " + d["mods"])
                    if d["codes"]:
                        meta.append("build: " + d["codes"])
                    if meta:
                        lines.append("      " + " | ".join(meta))
                elif d["mods"]:
                    lines.append("      mods: " + d["mods"])
            if r.get("site_updates"):
                lines.append("  Cambios recientes en web / simulador / instalador (7 días):")
                for s in r["site_updates"]:
                    lines.append("    " + s)

    lines.append("")
    lines.append("-" * 78)
    lines.append(
        "Nota: los firmware modificados no están avalados por los fabricantes. "
        "Antes de actualizar, haz copia de seguridad de ajustes y memorias y conserva el firmware original."
    )
    return "\n".join(lines)


def main() -> int:
    ap = argparse.ArgumentParser()
    ap.add_argument("--dry-run", action="store_true", help="imprimir informe, sin email ni estado")
    ap.add_argument("--no-email", action="store_true", help="guardar informe local sin enviar email")
    ap.add_argument("--retry-today", action="store_true", help="reenviar el informe de hoy si el correo falló")
    args = ap.parse_args()

    CONFIG_DIR.mkdir(parents=True, exist_ok=True)
    with LOCK_FILE.open("a+", encoding="utf-8") as lock:
        try:
            fcntl.flock(lock.fileno(), fcntl.LOCK_EX | fcntl.LOCK_NB)
        except BlockingIOError:
            log("Otra instancia está en ejecución; se aborta")
            return 0

        now = dt.datetime.now(MADRID)
        today = now.strftime("%Y-%m-%d")
        state = load_json(STATE_FILE, {})
        state.setdefault("seen", {})
        cfg = load_config()

        if args.retry_today:
            if state.get("last_email_date") == today:
                log("Reintento: el correo de hoy ya fue enviado")
                return 0
            if not REPORT_FILE.exists():
                log("Reintento: no existe informe local para reenviar")
                return 1
            body = REPORT_FILE.read_text(encoding="utf-8")
            subject = f"📻 Estado diario de firmwares · {now.strftime('%d/%m/%Y')} (reintento)"
            try:
                send_email(cfg, subject, body)
                state["last_email_date"] = today
                state["unsent_reports"] = []
                save_json(STATE_FILE, state)
                log("Reintento: email enviado correctamente")
                return 0
            except Exception as e:
                log("Reintento: ERROR envío email: " + str(e))
                return 1

        cache = load_json(CACHE_FILE, {})
        results = []
        errors = []
        new_items = []

        for p in PROJECTS:
            key = p["key"]
            fresh = True
            try:
                r = CHECKERS[key](state, p)
                cache[key] = {"result": r, "checked_at": now.isoformat()}
            except Exception as e:
                fresh = False
                errors.append(f"{p['name']}: {type(e).__name__}: {e}")
                log(f"ERROR {key}: {e}")
                cached = cache.get(key)
                if cached and cached.get("result"):
                    r = dict(cached["result"])
                    r["cached_at"] = cached.get("checked_at", "")
                    r["notes"] = ""
                else:
                    r = {
                        "latest": "desconocida",
                        "date": "",
                        "notes": "",
                        "fingerprint": "",
                        "extra": "",
                    }

            prev = state["seen"].get(key, {})
            installed = p["installed"]
            latest = r["latest"]
            first_run = not prev
            if key == "ft891":
                newer = bool(r.get("dist"))
            elif key == "ft710":
                newer = latest != installed
            else:
                newer = latest != installed and ver_gt(latest, installed)
            if fresh:
                fingerprint_changed = bool(prev) and prev.get("fingerprint") != r["fingerprint"]
                if first_run:
                    is_new = newer or bool(r.get("first_run_highlight"))
                else:
                    is_new = (prev.get("version") != latest) or fingerprint_changed
            else:
                is_new = False
            r["is_new"] = is_new
            r["newer_than_installed"] = newer
            r["status"] = (
                "ERROR DE CONSULTA" if not fresh
                else "NUEVO" if is_new
                else "PENDIENTE DE ACTUALIZAR" if newer
                else "SIN CAMBIOS"
            )
            results.append((p, r))
            if is_new:
                new_items.append((p, r))
            if fresh and not args.dry_run:
                state_new = {
                    "version": latest,
                    "fingerprint": r["fingerprint"],
                    "dist": r.get("dist"),
                    "checked_at": now.isoformat(),
                }
                if state_new != prev:
                    state["seen"][key] = state_new
            log(f"{key}: instalada={installed} ultima={latest} estado={r['status']}")

        if not args.dry_run:
            save_json(CACHE_FILE, cache)

        report = build_report(now, results, errors, new_items)
        REPORT_FILE.write_text(report, encoding="utf-8")
        dated = CONFIG_DIR / f"resumen_{today}.txt"
        dated.write_text(report, encoding="utf-8")
        for old in sorted(CONFIG_DIR.glob("resumen_20*.txt"))[:-30]:
            try:
                old.unlink()
            except OSError:
                pass
        log("Informe local guardado en " + str(REPORT_FILE))

        if args.dry_run:
            print(report)
            return 0

        state["last_report_date"] = now.isoformat()
        if args.no_email:
            save_json(STATE_FILE, state)
            return 0

        subject = (
            f"📻 Novedades de firmwares · {now.strftime('%d/%m/%Y')}"
            if new_items
            else f"📻 Estado diario de firmwares · {now.strftime('%d/%m/%Y')}"
        )
        body = report
        unsent = [u for u in state.get("unsent_reports", []) if u.get("date") != today]
        if unsent:
            prev_blocks = []
            for u in unsent[-2:]:
                p = Path(u["path"])
                if p.exists():
                    prev_blocks.append(f"AVISO: informe del {u['date']} no se pudo enviar.\n" + p.read_text(encoding="utf-8"))
            if prev_blocks:
                body = "\n\n" + ("=" * 78 + "\n").join(prev_blocks) + "\n\n" + ("=" * 78 + "\n") + report

        try:
            send_email(cfg, subject, body)
            state["last_email_date"] = today
            state["unsent_reports"] = []
            log("Email enviado a " + cfg["TO_EMAIL"])
            rc = 0
        except Exception as e:
            log("ERROR envío email: " + str(e))
            print("ERROR envío email: " + str(e), file=sys.stderr)
            unsent.append({"date": today, "path": str(dated)})
            state["unsent_reports"] = unsent[-2:]
            rc = 1
        save_json(STATE_FILE, state)
        return rc


if __name__ == "__main__":
    raise SystemExit(main())
```
