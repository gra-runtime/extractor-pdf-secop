Herramienta para transformar expedientes contractuales escaneados en PDF en un archivo JSON plano de **15 claves**, normalizado y listo para alimentar flujos de automatización en SECOP II.

> **Parte 1 de un flujo en dos etapas:** `extractor-pdf-secop` (extracción y validación documental) → `bot-secop-regimen-especial` (diligenciamiento asistido de borradores).

## El problema (cuello de botella)
En procesos de contratación pública, revisar manualmente expedientes escaneados extensos (muchas veces de 20 a 70 MB) para transcribir objeto, plazos, valores en letras, CDP, códigos UNSPSC, fechas del acta de inicio y correos del SIGEP consume mucho tiempo y genera errores de digitación. Además, los archivos pesados suelen fallar por límites de red o consumo excesivo de cuota.

## La solución
El diseño responde al flujo operativo real:
- **Esquema estricto de 15 claves** en orden fijo (`<numero_contrato>.json`), listo para ser consumido sin edición intermedia por un bot RPA.
- **Normalización determinista en español:** verifica el valor numérico contra el valor en letras, convierte plazos comerciales (`1 mes = 30 días`, `1 año = 360 días`), unifica fechas a `DD/MM/YYYY`, limpia cédulas y códigos UNSPSC, y normaliza correos en minúsculas.
- **Optimización local de PDF (sin programas externos):** comprime archivos pesados con `PyMuPDF` + `Pillow` (**120 DPI · JPEG 60 · escala de grises**), guarda una copia completa `*_comprimido.pdf` sin tocar el original y, cuando el PDF tiene capa de texto, filtra únicamente las páginas clave (Estudios previos/UNSPSC, primera hoja de vida SIGEP, contrato, Acta de inicio y CDP) para ahorrar tokens.
- **Operación desatendida en escritorio:** app nativa en **Python + Tkinter** (y compilador 1 clic `compilar_exe.bat` para generar `EXTRACTOR.exe`), cola dinámica sin duplicados, checkpoint (`cola_extractor.json`), pausa/reintentos inteligentes ante límites `429`/`503`/timeout y selector de modelo (`gemini-3.5-flash-lite` / `gemini-helium`).
- **Doble modalidad:** interfaz web (React + Vite + Express, hasta 50 MB) con calibración y generador JSZip del paquete local para Windows (hasta 100 MB).

## Enfoque de desarrollo y rol
Este proyecto fue desarrollado apoyándome en herramientas de programación asistida y *prompting* (como **Google AI Studio**). El valor principal estuvo en **identificar el cuello de botella real, definir las reglas de negocio y auditoría, detectar fallos en uso real** (límites de tamaño, rutas con tildes en Windows, errores `429`, compatibilidad de Tkinter en Python 3.12, empaquetado `.exe`) **y articular una solución práctica de extremo a extremo**.

## Uso rápido (Windows)
1. Descarga el paquete desde el botón **Descargar para PC** en la app web y descomprímelo.
2. Ejecuta **`ejecutar_extractor.bat`** (o **`compilar_exe.bat`** para generar `EXTRACTOR.exe`).
3. Configura tu `GEMINI_API_KEY` (se guarda únicamente en tu equipo en `config_local.json`).
4. Selecciona tu carpeta de salida, agrega uno o varios PDFs y pulsa **Iniciar cola**.

> **Privacidad:** este repositorio no incluye claves privadas, contratos reales ni datos de terceros.

## Autor
**Desarrollado por Gonzalo Rugeles Aroca**  
GitHub: [@gra-runtime](https://github.com/gra-runtime)
