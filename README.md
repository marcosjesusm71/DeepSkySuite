# DeepSkySuite · Software de astrofotografía para Seestar y DWARF

**🌐 Web oficial: [www.deepskysuite.com](https://www.deepskysuite.com)** · [English](https://www.deepskysuite.com/en/) ·
[Galería](https://www.deepskysuite.com/galeria) · [Manuales (PDF)](https://www.deepskysuite.com/manuales/DeepSkyCopilot-manual.pdf)

Software gratuito de astrofotografía de cielo profundo para **smart telescopes** en macOS y Windows. Dos aplicaciones que funcionan juntas o por separado:

- **DeepSkyCopilot**: copiloto de captura, alineación polar y control de telescopios ASCOM Alpaca. Captura toda la
  noche por ti.
- **DeepSkyForce**: apilado y procesado de astrofotografía. Apila y procesa tus FITS en un clic.

**English:** DeepSkySuite is free astrophotography software for macOS and Windows. **DeepSkyCopilot** automates capture and polar alignment via ASCOM Alpaca and has been tested with ZWO Seestar S30, S30 Plus, S30 Pro, S50, and S50 Pro. DWARF control has not been tested with Copilot. **DeepSkyForce** stacks and processes FITS files and has been tested with images from all five Seestar models and DWARF. Website: https://www.deepskysuite.com/en/ ·
Download: [latest release](../../releases/latest).

> **El uso de las aplicaciones es gratuito.** Cualquiera puede descargarlas y usarlas, sin caducidad.

## Ayuda y contacto

- **Botón «Mensajes»** en la cabecera de las dos apps: cuenta el error o la idea, añade
  capturas si quieres y la app adjunta el registro del día. Cuando se resuelve, la app te
  avisa con la respuesta.
- **Correo:** deepskysuite@gmail.com
- **Apoyar el proyecto (opcional):** https://ko-fi.com/deepskysuite

## Requisitos

- macOS 13 o posterior en un Mac con Apple Silicon (M1 a M5). No hay versión para Mac Intel.
- Windows 10 u 11 de 64 bits.
- ASTAP (para resolver las fotos) se instala desde la propia app.

## Hardware probado

- **DeepSkyCopilot:** probado con ZWO Seestar S30, S30 Plus, S30 Pro, S50 y S50 Pro. El control de DWARF aún no se ha probado.
  La app utiliza ASCOM Alpaca para el control de telescopios.
- **DeepSkyForce:** probado con imágenes de esos cinco modelos Seestar y de DWARF. Con cámaras mono apila un solo
  filtro (luminancia, Hα…).

## Descarga

Entra en [la última versión](../../releases/latest) y descarga el zip de tu sistema:

- `DeepSkySuite-MacOS-AAAA-MM-DD.zip`
- `DeepSkySuite-Windows-AAAA-MM-DD.zip`

Cada zip contiene las dos aplicaciones. Descomprímelo y sustituye las versiones
anteriores por las nuevas. A partir de ahí, las aplicaciones avisan solas cuando hay
una nueva, muestran sus novedades y se actualizan.

## Primera apertura

Las apps no están firmadas por Apple ni Microsoft, así que el sistema avisa la primera vez.

- **macOS 15 (Sequoia) o posterior:** si aparece un aviso de que la app no se
  puede verificar, ciérralo, abre **Ajustes del Sistema → Privacidad y seguridad**,
  baja hasta el mensaje sobre la app y pulsa **Abrir igualmente** (te pedirá la
  contraseña). Hay que hacerlo **una vez con cada app**: primero con una y luego con la otra.
- **macOS 14 o anterior:** haz clic derecho sobre la app → **Abrir** → **Abrir** (también
  con cada app).
- **Windows:** si aparece SmartScreen, pulsa **Más información → Ejecutar de todas formas**.
- **Si Windows Defender o el antivirus la bloquea:** es un falso positivo habitual en apps
  sin firmar. Si el aviso lo ofrece, pulsa **Más información → Ejecutar de todas formas**; si
  ha puesto el `.exe` en cuarentena, restáuralo desde **Seguridad de Windows → Protección
  antivirus y contra amenazas → Historial de protección → Restaurar**.

## Privacidad

Las apps envían estadísticas anónimas de uso (se desactivan en Ajustes). Todos los detalles en
https://www.deepskysuite.com/privacidad

## Novedades

- [DeepSkyForce](releases/DeepSkyForce.txt)
- [DeepSkyCopilot](releases/DeepSkyCopilot.txt)

---

Software gratuito, ofrecido sin garantías. Contacto: deepskysuite@gmail.com
