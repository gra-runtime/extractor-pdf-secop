# Política de Seguridad, Privacidad y Cumplimiento — EXTRACTOR

**Soporte técnico:**
- **Responsable:** Gonzalo Jose Rugeles Aroca
- **Correo electrónico:** [gonzalo.ra2@protonmail.com](mailto:gonzalo.ra2@protonmail.com)
- **GitHub:** [@gra-runtime](https://github.com/gra-runtime)

## 1. Principio de diseño: Privacidad y Seguridad desde el Diseño
**EXTRACTOR** incorpora controles técnicos y operativos orientados a la **minimización de datos**, la **preservación de documentos originales** y la **supervisión humana obligatoria**, para apoyar un uso responsable acorde con la normativa colombiana vigente.

> **Aviso de responsabilidad compartida:** Esta herramienta provee salvaguardas técnicas y advertencias preventivas, pero el cumplimiento legal final depende de las autorizaciones, políticas internas y verificación humana del usuario y de la entidad correspondiente. Este documento tiene carácter informativo y no constituye asesoría jurídica formal.

## 2. Controles técnicos implementados
- **Aviso previo obligatorio (*Aviso antes de continuar*):** lectura y aceptación expresa antes de procesar PDFs.
- **Censura local irreversible (Paso 1):** miniaturas en 2 columnas para ubicar anexos sensibles y aplicar **Difuminar** (pixelado + blur fuerte) o **Tachar** (bloque sólido), rasterizando a ≥ 130 DPI sin capa de texto subyacente.
- **Preservación del original y nombre limpio:** no sobrescribe el archivo fuente; genera `<numero_contrato>_censurado_opt.pdf`. **Importante:** esta copia permanece en la carpeta de salida y puede conservar datos en hojas no censuradas; revísala y elimínala después de finalizar el trámite.
- **Minimización manual (Paso 2):** solo las hojas marcadas manualmente se empaquetan en un PDF temporal (`extractor_sel_*.pdf`) que se borra al finalizar con éxito, limpiar la lista o cerrar la app.
- **Aislamiento de credenciales por usuario:** la clave API nunca se incrusta en el código, ZIP ni `EXTRACTOR.exe`; se guarda en `%LOCALAPPDATA%\EXTRACTOR\user_key.json` (nunca en `config_local.json`, que se limpia automáticamente de claves heredadas).
- **Advertencia contra compartir la carpeta completa:** `config_local.json` (en versiones previas puede conservar la clave API), `cola_extractor.json`, `historial_extractor.json`, `reporte_extractor.csv` y `diagnostico_extractor.json` pueden contener credenciales o datos personales. **No compartas la carpeta completa**; para distribuir usa únicamente `dist_entrega\EXTRACTOR.exe`.
- **Botón `Limpiar datos locales`:** permite abrir las carpetas de datos/clave/salida y borrar de forma rápida (total o selectiva) los archivos locales y copias PDF generadas.
- **Supervisión humana:** inspector editable con alertas (valor numérico vs. valor en letras) y recordatorio de validar cada dato antes de publicarlo en SECOP II.

## 3. Marco normativo colombiano de referencia
- **Constitución Política de Colombia (Art. 15):** derecho fundamental a la intimidad y al *habeas data*.
- **Ley Estatutaria 1581 de 2012:** principios de finalidad, libertad, seguridad, confidencialidad y acceso restringido.
- **Decreto 1377 de 2013 (compilado en el DUR 1074 de 2015, Título 2, Capítulo 25):** medidas de seguridad y cuidado especial sobre datos personales y sensibles.
- **Ley 1712 de 2014 (Transparencia y Acceso a la Información Pública):** equilibrio entre publicidad contractual y reserva de información privada o sensible.
- **Ley 594 de 2000 (Ley General de Archivos):** preservación del expediente original al trabajar sobre copias derivadas.
- **Ley 80 de 1993, Ley 1150 de 2007 y reglas de SECOP II:** deber de verificación humana antes de publicar información oficial.

## 4. Obligaciones del usuario
1. Procesar únicamente documentos autorizados conforme a las políticas de la entidad.
2. Retirar o censurar manualmente anexos sensibles (cédulas, exámenes médicos, anexos privados) antes del envío.
3. Seleccionar únicamente las hojas requeridas (estudios previos, contrato y acta de inicio).
4. Usar una clave de API personal e intransferible asociada a un proyecto con **facturación activa** cuando procese documentos con datos sensibles.
5. **No compartir nunca la carpeta completa de la aplicación**, ni `config_local.json`, cola, historial, reportes o diagnóstico.
6. **Revisar y eliminar** la copia `<numero_contrato>_censurado_opt.pdf` (y copias no censuradas) en la carpeta de salida cuando concluya el trámite, usando **`Limpiar datos locales`** para borrar los archivos residuales.
7. Verificar cada campo extraído contra el documento original antes de publicarlo en SECOP II.
