MediaCatalog v1.5b — README
=================================

Descripción
-----------
MediaCatalog es una herramienta de catalogación e inspección rápida de archivos multimedia y documentos. Permite:
- Indexar carpetas o discos completos, guardando nombre, ruta, tamaño, fecha y *miniaturas* (solo para JPG/JPEG).
- Extraer rasgos visuales (histogramas) de imágenes para **búsqueda por similitud** dentro de la app.
- **Pausar** y **reanudar** la indexación sin perder progreso; si se detiene, al volver continúa donde lo dejó.
- Buscar por nombre, extensión, rango de fechas y carpeta base.
- Exportar resultados **solo de JPG/JPEG** a **Excel** (con miniaturas) o a **HTML** (galería ligera con carga perezosa de miniaturas).
- Mostrar diagnósticos básicos de la base de datos.

Requisitos
----------
• **Windows 10/11 (64-bit)** recomendado.
• Si ejecutas desde código fuente: **Python 3.11+ (probado con 3.13)**.
• Dependencias Python:
  - PyQt5
  - Pillow
  - numpy
  - psutil
  - openpyxl (solo para exportar Excel)
  - opencv-python-headless *(opcional, para similitud por imagen)*
  - pyinstaller *(solo si vas a compilar a EXE)*

Sugerencias de hardware:
- Disco con permisos de lectura sobre los medios a catalogar.
- Memoria 4 GB o superior.
- Espacio en disco adicional para la base de datos y las miniaturas (`thumbnails/`).

Instalación / Ejecución
-----------------------
**Opción A — Ejecutar EXE (portable):**
1. Copia la carpeta del programa a tu equipo.
2. Asegúrate de que en la raíz están `MediaCatalog.exe` (o similar), `icon.ico` y este `readme.txt`.
3. Ejecuta el EXE.

**Opción B — Ejecutar desde fuente:**
1. Instala Python 3.11+.
2. `pip install -r requirements.txt` (o instala los paquetes listados arriba).
3. `python MediaCatalog_v1.5b.py`

**Compilar con PyInstaller (opcional):**
- Ejemplo: `pyinstaller --noconsole --onefile --icon=icon.ico MediaCatalog_v1.5b.py`
- También puedes usar tu `mediacatalog.spec`. Asegúrate de que incluye `icon.ico`.

Base de datos y miniaturas
--------------------------
- La BD por defecto se guarda en `media_catalog.db` en el directorio de la app (puedes cambiarla desde **Cambiar/Crear BD**).
- Las miniaturas se crean **solo para JPG/JPEG** y se guardan en `thumbnails/`.
- Cada archivo indexado guarda `base_name` (nombre de la carpeta madre) y datos del disco (letra/etiqueta) para filtrar y exportar.

Indexación (con Pausa/Reanudar)
-------------------------------
1. Ve a la pestaña **Indexar**.
2. Selecciona la carpeta a indexar y, si quieres, ajusta las extensiones (por defecto están preparadas).
3. Pulsa **Indexar** (botón **verde**). Mientras indexa, el botón se vuelve **naranja**.
4. **Pausar ▮▮** congela el proceso sin perder estado. **Continuar ▶** reanuda.
5. **Detener ■** guarda el punto alcanzado para continuar más tarde sin duplicados ni reindexar lo ya procesado.
6. El progreso queda guardado en `index_state.json`. La indexación salta archivos que no cambiaron (mismo tamaño/fecha).

Búsqueda
--------
- **Buscar (texto)**: por nombre (parcial), extensión, fechas, y base/carpeta madre.
- **Buscar por Imagen**: selecciona una imagen, ajusta el **Umbral** (0–1) y el **Máx. resultados** (por defecto **5**).
  Se muestra una tabla de coincidencias con **porcentaje de similitud**.

Exportar (JPG/JPEG)
-------------------
- **Excel**: crea un `.xlsx` con miniaturas para los JPG/JPEG (si existen), además de nombre, extensión, tamaño, fecha, ruta y base.
- **HTML**: genera una galería **ligera** (no carga miniaturas al inicio).
  En la página:
  - Filtro de **nombre** en vivo.
  - Selector de **miniaturas**: *Off/64/182/256*. Solo carga miniaturas de los ítems **visibles** (carga perezosa).
- **Importante**: el HTML exportado no incluye búsqueda por similitud (esta función vive en la app).

Ayuda
-----
- Botón **Ayuda** (cruz roja / ❓) en la barra superior abre este `readme.txt` que debe estar en la **raíz del EXE**.

Solución de problemas
---------------------
• **No veo miniaturas en HTML**: en el selector de la página, elige 64/182/256. La carga es “perezosa” y solo para elementos visibles.
• **Similitud por imagen da pocos resultados**: asegúrate de haber indexado imágenes JPG/JPEG (con rasgos). Sube el umbral si ves muchos resultados irrelevantes o bájalo si ves pocos.
• **openpyxl no encontrado** al exportar Excel: instala `openpyxl`.
• **El icono no se ve en la barra de tareas** al compilar: usa `--icon=icon.ico` y asegúrate de que el `.spec` incluye el icono.
• **Rendimiento**: usa miniaturas 64 o 128 para catálogos grandes. Evita cargar miniaturas en HTML si no las necesitas (modo Off).
• **Permisos**: ejecuta con permisos suficientes para leer las carpetas/discos a indexar.

Cambios en v1.5b
----------------
- Pausar/Reanudar indexación con reanudación exacta tras detener/cerrar.
- Botones con colores/estado (verde/naranja/rojo) e iconografía “pause/stop”.
- Icono `icon.ico` aplicado a ventana y barra de tareas; icono grande en la cabecera.
- Ayuda abre `readme.txt` de la carpeta raíz.
- Exportación HTML/Excel **solo JPG/JPEG**. HTML con miniaturas perezosas (Off/64/182/256).
- Búsqueda por imagen en la app: **máx. resultados 5** por defecto y **porcentaje de similitud** visible.

Licencia de uso (resumen)
-------------------------
Esta aplicación es de **uso libre** (gratuito) para usuarios finales. **No está permitido** revenderla ni **instalarla en terceros equipos** sin el permiso expreso del autor.

Créditos
--------
Autor: **graficament | Juanjo Martín** — http://www.graficament.com
