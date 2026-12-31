# EXTRACTOR — Paquete local de escritorio (Windows)

Desarrollado por **Gonzalo Jose Rugeles Aroca** ([@gra-runtime](https://github.com/gra-runtime))  
Soporte: **gonzalo.ra2@protonmail.com**

## Uso rápido
1. Descomprime esta carpeta en tu PC (por ejemplo `C:\EXTRACTOR`).
2. Haz doble clic en **`ejecutar_extractor.bat`**.
   - Verifica e instala automáticamente las dependencias (`requirements.txt`).
   - Abre la ventana nativa **EXTRACTOR** (Python + Tkinter, sin Node.js ni Playwright).
3. La primera vez ingresa tu `GEMINI_API_KEY` (se guarda únicamente en tu PC en `config_local.json`, nunca dentro del ZIP).
4. Elige tu **Carpeta de salida**, ajusta si deseas **Optimizar PDFs mayores a X MB** (por defecto **15 MB**), agrega uno o varios PDFs (hasta **100 MB** cada uno) y pulsa **Iniciar cola**.

## Flujo de privacidad y seguridad (100% local antes del envío)
1. **Aviso antes de continuar:** al pulsar **Agregar PDF(s)** se muestran las 6 indicaciones obligatorias de seguridad y protección de datos.
2. **Paso 1 — Censura manual con vista previa y optimización:** se abre el PDF con una tira lateral de **miniaturas en vivo** para identificar rápidamente las hojas con datos sensibles (cédulas, exámenes médicos, anexos privados). Dibuja recuadros con el mouse para **Difuminar** (pixelado + blur fuerte irreversible) o **Tachar** (bloque sólido). Al confirmar se genera un nuevo PDF optimizado (`*_censurado_opt.pdf`) en tu carpeta de salida sin alterar el original y eliminando la capa de texto oculto en las hojas censuradas.
3. **Paso 2 — Selección manual de hojas:** se abre ese nuevo PDF ya censurado y optimizado con miniaturas y selector de rango (`1-3, 12, 20-22`) para marcar únicamente las hojas necesarias (estudios previos, contrato y acta de inicio). Solo esas hojas viajan en un archivo temporal que se elimina automáticamente al finalizar, limpiar la lista o cerrar la aplicación.
4. **Ayuda y seguridad:** botón permanente en la barra superior con todas las indicaciones y datos de soporte (**Gonzalo Jose Rugeles Aroca - Correo: gonzalo.ra2@protonmail.com**).

Consulta el archivo **`SECURITY.md`** incluido en este paquete para el detalle del marco de seguridad, privacidad desde el diseño y referencia a la normativa colombiana de protección de datos.

## Funciones para lotes grandes
- **Cola dinámica**: puedes agregar más PDFs mientras el lote está corriendo.
- **Detener / Reanudar seguro**: pausa limpiamente al terminar el PDF actual; por seguridad, cualquier pendiente de una sesión anterior debe volver a pasar por el flujo de censura y selección.
- **Reintentar errores**: reprocesa únicamente los archivos que fallaron conservando su filtro temporal de hojas seleccionadas.
- **Tolerancia a cuota**: usa por defecto `gemini-3.5-flash-lite` (puedes cambiarlo a `gemini-helium` en la barra superior), pausa de 2.5 s entre PDFs, reintentos inteligentes ante límites por minuto/503 y mensajes claros si se agota la cuota diaria.
- **PDFs pesados con tildes**: lectura binaria para Files API (>15 MB) con timeout explícito de red.

## Generar ejecutable `EXTRACTOR.exe` (opcional)
Si prefieres un solo archivo `EXTRACTOR.exe` sin consola ni `ejecutar_extractor.bat`:
1. Haz doble clic en **`compilar_exe.bat`** (instala PyInstaller y compila en ~1–3 minutos).
2. Al finalizar se creará **`EXTRACTOR.exe`** en esta misma carpeta. Su configuración (`config_local.json`), cola e historial se guardan siempre junto al `.exe`.

## Archivos del paquete
- `ejecutar_extractor.bat` — Lanzador 1 clic en Windows.
- `compilar_exe.bat` — Generador 1 clic del ejecutable nativo `EXTRACTOR.exe` con PyInstaller.
- `requirements.txt` — Dependencias (`google-genai`, `pymupdf`, `Pillow`).
- `app_extractor.py` — Interfaz nativa Tkinter con miniaturas para censura y selección manual, cola dinámica e inspector editable.
- `extractor_core.py` — Motor local de censura irreversible, optimización PDF, extracción (inline ≤ 15 MB, Files API hasta 100 MB) y normalizador de 15 claves.
- `perfil_calibracion.json` — Tu perfil activo de calibración exportado desde la web.
- `SECURITY.md` — Política de seguridad, privacidad desde el diseño y cumplimiento normativo colombiano.

En ejecución se generan en esta misma carpeta: `config_local.json`, `cola_extractor.json`, `reporte_extractor.csv`, `historial_extractor.json` y `diagnostico_extractor.json`.

