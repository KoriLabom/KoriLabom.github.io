# SETUP — Buscador de pasajes Smiles (millas)

Esta guía es para vos (Mateo), que corrés en **Windows con PowerShell**. Yo (Claude Code)
corro en un entorno Linux en la nube, así que **no puedo instalar ni loguearme en Smiles por vos**:
los pasos de instalación local y la captura del HAR los hacés vos a mano siguiendo esto.

> Metodología: trabajamos en el loop **EXPLORAR → PLANIFICAR → VALIDAR → EJECUTAR → REVISAR**
> y frenamos al final de cada fase para que vos valides. Estamos cerrando la **FASE 0**.

---

## 0. Qué es Printing Press y por qué lo usamos

Smiles (el programa de millas de GOL) **no tiene API pública ni documentada**. La web usa una
API interna. Para hablarle sin escribir un scraper a mano, usamos **Printing Press**, que
genera un **CLI agent-native** a partir de un archivo **HAR** capturado del navegador.

El proyecto tiene dos piezas:

| Pieza | Repo | Para qué sirve |
|---|---|---|
| **Generador** | [`mvanhorn/cli-printing-press`](https://github.com/mvanhorn/cli-printing-press) | El binario que toma un HAR y genera el CLI. |
| **Librería** | [`mvanhorn/printing-press-library`](https://github.com/mvanhorn/printing-press-library) | Catálogo de CLIs ya hechos por la comunidad (~209). |

---

## 1. Instalar el generador (`cli-printing-press`)

**Requisitos previos:**
- **Go 1.26.3+** → https://go.dev/dl/  (instalá el MSI de Windows)
- **Node.js + npm** → https://nodejs.org/
- **Claude Code** (ya lo tenés)

### En PowerShell

```powershell
# 1) Verificá Go
go version        # tiene que decir go1.26.3 o superior

# 2) Instalá el binario del generador
go install github.com/mvanhorn/cli-printing-press/v4/cmd/cli-printing-press@latest

# 3) Asegurate de que el bin de Go esté en el PATH (normalmente %USERPROFILE%\go\bin)
$env:Path += ";$env:USERPROFILE\go\bin"
# (para que quede permanente: System > Variables de entorno > agregá %USERPROFILE%\go\bin al PATH)

# 4) Verificá
cli-printing-press --version
```

### Instalar los skills de Printing Press en Claude Code

Así puedo invocar el generador como slash command (`/printing-press`):

```powershell
npx -y skills@latest add mvanhorn/cli-printing-press/skills --skill "*" -g -a claude-code -y
```

> ⚠️ **Nota Windows:** el subcomando `regen-merge` es solo macOS/Linux. No lo necesitamos
> para generar de cero, así que no es bloqueante. Si algo falla por esto, avisame.

---

## 2. ¿Ya existe un CLI de Smiles reutilizable? (revisión de la librería)

Revisé la librería de la comunidad (https://printingpress.dev — ~209 CLIs). Lo relacionado a vuelos:

- **`flight-goat`** — Google Flights + Kayak + FlightAware (vuelos en efectivo, **no millas Smiles**).
- **`seats-aero`** — disponibilidad de pasajes con millas (award travel), pero **no cubre Smiles/GOL**.
- **`alaska-airlines`** — millas de Alaska, no aplica.

**Conclusión:** no hay un CLI de Smiles listo. Lo vamos a **generar desde tu HAR** en la FASE 1.
(Si en el futuro querés vuelos en efectivo, `flight-goat`/`seats-aero` son buenos complementos.)

---

## 3. Capturar el HAR de Smiles (lo hacés vos)

El HAR es una "grabación" del tráfico de red del navegador. Con él, Printing Press deduce
las llamadas internas de disponibilidad de Smiles.

### Paso a paso (Chrome o Edge)

1. Andá a **https://www.smiles.com.ar/** y **logueate** con tu cuenta.
2. Abrí **DevTools**: tecla `F12` (o `Ctrl+Shift+I`).
3. Pestaña **Network** (Red).
4. Activá **Preserve log** (Conservar registro) ✅ y **Disable cache** ✅.
5. En el filtro, dejá **Fetch/XHR** (así ves solo las llamadas a la API, no imágenes/CSS).
6. **Hacé una búsqueda real y completa**, para que queden registradas las llamadas de disponibilidad:
   - Origen: p. ej. **EZE** (Buenos Aires)
   - Destino: p. ej. **MIA** (Miami) o **GRU** (San Pablo)
   - **Fecha de salida** concreta (una fecha con vuelos, no muy lejana)
   - **Una clase** (turista o ejecutiva)
   - Apretá **Buscar** y **esperá a que carguen los resultados** (que aparezcan los vuelos con millas).
7. Si podés, abrí **el detalle de un vuelo** (tarifas/impuestos) para que también quede esa llamada.
8. En la pestaña Network, **clic derecho sobre cualquier request → "Save all as HAR with content"**
   (o el botón ⬇️ "Export HAR").
9. Guardá el archivo como:

   ```
   .\capturas\smiles.har
   ```

   (es decir, dentro de la carpeta `capturas/` de este repo, con el nombre `smiles.har`).

### ⚠️ El HAR es SECRETO

El HAR **contiene tus cookies y tokens de sesión** (equivale a tu login). Por eso:

- Ya está en `.gitignore` (`capturas/*.har`) → **no se sube nunca al repo**.
- No lo compartas, no lo pegues en chats, no lo subas a ningún lado.
- Cuando la sesión venza, vas a tener que **recapturarlo** (ver más abajo).

---

## 4. Credenciales / sesión (se completa en FASE 1)

Una vez generado el CLI, los tokens/cookies de Smiles van a ir en un archivo **`.env`**
(versionamos solo `.env.example` como plantilla). **Nunca** hardcodeados.

- Las sesiones de Smiles **caducan** (típicamente en horas/días). Cuando el CLI tire error de
  auth (exit code `4`), tenés que **renovar** las credenciales: recapturás el HAR o copiás las
  cookies nuevas al `.env`. El procedimiento exacto lo documento acá cuando vea qué pide la API
  interna (eso lo determino al generar el CLI en la FASE 1).

---

## ✋ FRENO — Fin de FASE 0

Antes de seguir a la **FASE 1 (generar el CLI)** necesito tu OK y que:

1. ✅ Hayas instalado `cli-printing-press` (`cli-printing-press --version` funciona).
2. ✅ Hayas dejado el HAR en `./capturas/smiles.har`.

**Cuando lo tengas listo, decímelo y arranco la FASE 1.**
