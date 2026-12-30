Herramienta para transformar expedientes contractuales escaneados en PDF en un archivo JSON plano de **15 claves**, normalizado y listo para alimentar flujos de automatización en SECOP II.

> **Parte 1 de un flujo en dos etapas:** `extractor-pdf-secop` (optimización, extracción y validación documental) → `bot-secop-regimen-especial` (diligenciamiento asistido de borradores en SECOP II).

Disponible en dos modalidades:
- **Aplicación web** (React + Vite + Express): procesa PDFs de hasta **50 MB**, permite calibrar perfiles de lectura, revisar/editar cada campo y descargar los JSON de forma individual o en ZIP.
- **Paquete local de escritorio para Windows** (Python + Tkinter): se descarga con un clic desde **Descargar para PC** en la web y procesa lotes grandes de hasta **100 MB por PDF** directamente desde tu equipo (con opción de generar un ejecutable `EXTRACTOR.exe`).

---

## El problema (cuello de botella)

En procesos de contratación pública, revisar manualmente expedientes escaneados extensos (muchas veces de 20 a 70 MB) para transcribir objeto, plazos, valores en letras, CDP, códigos UNSPSC, fechas del acta de inicio y correos del SIGEP consume mucho tiempo y genera errores de digitación. Además, los archivos pesados suelen fallar por límites de red o agotar rápidamente la cuota de la API.

---

## La solución

### Salida JSON estricta (15 claves en orden fijo)
Cada contrato se exporta como `<numero_contrato>.json` (reemplazando caracteres no válidos por `-`) con normalización determinista en español: verifica el valor numérico contra el valor en letras, convierte plazos comerciales (`1 mes = 30 días`, `1 año = 360 días`), unifica fechas a `DD/MM/YYYY`, deja la cédula solo en dígitos, deduplica códigos UNSPSC y normaliza el correo en minúsculas.

```json
{
  "numero_contrato": "2498-2026",
  "objeto": "Prestación de servicios profesionales...",
  "plazo_dias": 90,
  "valor_total": 12000000,
  "nombre_contratista": "NOMBRE COMPLETO",
  "cedula_contratista": "1234567890",
  "numero_cdp": "1234",
  "valor_cdp": 12000000,
  "codigo_unidad": "00-00-00",
  "fecha_suscripcion": "15/01/2026",
  "fecha_inicio": "01/02/2026",
  "fecha_terminacion": "30/04/2026",
  "codigo_unspsc": "80111600, 81112000",
  "correo_contratista": "correo@ejemplo.com",
  "localizacion": "VALLEDUPAR"
}
```

### Optimización automática de PDFs (antes de procesarlos)
En la app local de Windows, antes de enviar un expediente a Gemini se ejecuta este flujo automático (activable según tamaño con la casilla **Optimizar PDFs mayores a [15] MB**, donde `0` comprime todos, y editable en **`Ajustes`**):

1. **Compresión inteligente sin programas externos (`PyMuPDF` + `Pillow`):**
   - Páginas escaneadas o con imágenes se re-renderizan a **120 DPI · Calidad JPEG 60 · Escala de grises** (ajustable entre 90–200 DPI, calidad 40–90 y color/gris).
   - Páginas de texto vectorial puro se conservan intactas para no perder nitidez.
   - Guarda siempre una copia completa **`<nombre>_comprimido.pdf`** en tu carpeta de salida sin tocar el original (si no logra reducir peso, conserva copia del original).
2. **Filtro de páginas clave (ahorro real de tokens):**
   - Si el PDF tiene capa de texto embebido (≥ 25% de páginas con texto) y detecta al menos 3 de las 5 secciones clave (**Estudios previos/UNSPSC**, **primera hoja de vida SIGEP**, **contrato**, **Acta de inicio** y **CDP**), arma un PDF temporal solo con esas páginas (máx. 24 págs) y lo elimina al terminar.
   - Si es 100% escaneado sin capa de texto, envía todas las páginas ya comprimidas para no omitir ningún dato.
3. **Envío óptimo a Gemini:**
   - Si el archivo resultante pesa **≤ 15 MB**, lo envía directo (*inline*).
   - Si supera **15 MB** (hasta **100 MB**), lo sube por **Files API** en lectura binaria (compatible con rutas y tildes en Windows) y lo borra de la nube al finalizar.

### Otros recursos de la app local (Windows)
- **Cola dinámica desatendida:** permite seguir agregando PDFs mientras procesa, omite duplicados y archivos ya completados en `historial_extractor.json`, y guarda pendientes en `cola_extractor.json` para reanudar luego.
- **Control y resiliencia:** botones **Detener** y **Reintentar errores**, pausa de 2.5 s entre archivos, reintentos inteligentes ante límites por minuto/503/timeout y detección inmediata de **cuota diaria agotada** o **`limit: 0`**.
- **Selector de modelo:** usa **`gemini-3.5-flash-lite`** por defecto (menor consumo de cuota) con opción de cambiar a **`gemini-helium`** desde la barra superior.

### Aplicación web
- Carga secuencial de PDFs (hasta **50 MB**; envío directo hasta 15 MB y Files API para archivos mayores).
- Vista de **Calibración** para ajustar el orden referencial de secciones y anclas textuales con un PDF modelo.
- Inspector editable con verificación de **valor total vs. valor en letras** y ubicación por página.
- Exportación individual (`.json`), por lotes (`.zip`) o guardado directo en carpeta (navegadores compatibles fuera de iframe).

---

## Enfoque de desarrollo y rol

Este proyecto fue desarrollado apoyándome en herramientas de programación asistida y *prompting* (como **Google AI Studio**). El valor principal no estuvo solo en generar código, sino en **identificar el cuello de botella operativo real, definir las reglas de negocio y auditoría, detectar fallos en uso real** (archivos pesados de hasta 70 MB, rutas con tildes en Windows, límites `429`, compatibilidad de fuentes Tkinter en Python 3.12, empaquetado `.exe`) **y articular una solución práctica de extremo a extremo**.

---

## Uso rápido

### Opción 1: App local de escritorio (Windows)
1. Abre la app web y pulsa **Descargar para PC** en la barra lateral.
2. Descomprime el archivo `extractor_local_YYYY-MM-DD.zip` en una carpeta (por ejemplo `C:\EXTRACTOR`).
3. Haz doble clic en **`ejecutar_extractor.bat`** (requiere Python instalado en el `PATH`).
   - Instala automáticamente `google-genai`, `pymupdf` y `Pillow`.
   - Abre la ventana nativa **EXTRACTOR** (sin Node.js ni Playwright).
4. La primera vez ingresa tu `GEMINI_API_KEY` (se guarda solo en tu equipo en `config_local.json`).
5. Elige la **Carpeta de salida**, ajusta la casilla **Optimizar PDFs mayores a X MB** si lo deseas, agrega uno o varios PDFs y pulsa **Iniciar cola**.
6. *(Opcional)* Si prefieres un solo archivo **`EXTRACTOR.exe`** nativo de Windows sin consola, haz doble clic en **`compilar_exe.bat`**; su configuración, cola e historial se guardan siempre junto al ejecutable.

### Opción 2: Ejecutar la app web en local
1. Instala las dependencias:
   ```bash
   npm install
   ```
2. Copia `.env.example` a `.env` y define tu variable:
   ```env
   GEMINI_API_KEY="TU_CLAVE_DE_GEMINI"
   ```
3. Inicia el entorno de desarrollo:
   ```bash
   npm run dev
   ```
4. Para compilar y ejecutar en producción:
   ```bash
   npm run build
   npm start
   ```

---

## Estructura del proyecto

```text
.
├── server.ts                # Servidor Express + endpoints /api/extract y /api/calibrate
├── shared/
│   └── contractSchema.ts    # Esquema de 15 claves, normalización en español y perfil base
├── src/
│   ├── App.tsx              # Contenedor principal y navegación
│   ├── components/          # Vistas (Procesar, Calibración, Esquema), tabla e inspector
│   └── lib/
│       ├── localPackage.ts  # Generador JSZip del paquete local Python + Tkinter
│       ├── folderAccess.ts  # Guardado directo en carpeta local (File System Access API)
│       ├── storage.ts       # Persistencia local de resultados y perfil
│       └── download.ts      # Descarga individual y por lotes en ZIP
├── index.html
├── package.json
└── .env.example
```

> **Privacidad y claves:** no subas archivos `.env`, `config_local.json`, `node_modules/`, `dist/` ni datos reales de contratos al repositorio. En la app local, tu clave API y tus historiales se almacenan únicamente en tu equipo fuera del ZIP.

---

## Autor

**Desarrollado por Gonzalo Rugeles Aroca**  
GitHub: [@gra-runtime](https://github.com/gra-runtime)


