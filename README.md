# 📋 ENC 6150/B158 — Checklist de Sensores de Temperatura

PWA (Progressive Web App) para verificar la ubicación de sensores de temperatura y configurar umbrales en Enclosures Ericsson 6150 y B158.

**Basado en:** Boletín PA1 — Ericsson, 2021-04-26  
**Aplica a:** Proyectos 1GIGA, Greenfields y 5G

---

## 🚀 Cómo subir a GitHub Pages e instalar en Android

### Paso 1 — Subir a GitHub

1. Ve a [github.com](https://github.com) e inicia sesión (o crea una cuenta gratuita).
2. Crea un nuevo repositorio: haz clic en **"New"** → dale un nombre, ej: `enc-checklist` → **"Create repository"**.
3. Sube los archivos. Puedes hacerlo de dos formas:

   **Opción A — Arrastrar y soltar (más fácil):**
   - Entra al repositorio recién creado.
   - Arrastra los 4 archivos (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) directamente a la página.
   - Haz clic en **"Commit changes"**.

   **Opción B — GitHub Desktop:**
   - Descarga [GitHub Desktop](https://desktop.github.com/).
   - Clona el repositorio y copia los archivos en la carpeta local.
   - Haz commit y push.

### Paso 2 — Activar GitHub Pages

1. En tu repositorio, ve a **Settings** → **Pages** (menú izquierdo).
2. En **"Source"**, selecciona la rama **`main`** y carpeta **`/ (root)`**.
3. Haz clic en **Save**.
4. En unos segundos verás la URL de tu app, algo como:
   ```
   https://tu-usuario.github.io/enc-checklist/
   ```

### Paso 3 — Instalar en Android

1. Abre **Google Chrome** en tu teléfono Android.
2. Navega a tu URL de GitHub Pages.
3. Chrome mostrará automáticamente un banner **"Agregar a pantalla de inicio"** — tócalo.
   - Si no aparece el banner: toca los **⋮ tres puntos** arriba a la derecha → **"Agregar a pantalla de inicio"**.
4. ¡Listo! La app aparecerá como ícono en tu pantalla de inicio y funcionará sin conexión.

---

## 📱 Contenido de la App

### Pestaña Checklist
6 pasos con instrucciones paso a paso y checklist interactivo:

| Paso | Descripción | Ubicación |
|------|-------------|-----------|
| 01 | Verificar posición actual Temp 3 | ENC 6150 |
| 02 | Reubicar sensor Temp 3 a la parte media | ENC 6150 |
| 03 | Verificar sensores Temp 1 y Temp 2 | ENC B158 |
| 04 | Configurar umbrales Amb Temp | Controladora |
| 05 | Configurar umbrales Batt Temp | Controladora |
| 06 | Verificar lecturas de los 3 sensores | Controladora / ESC-SCU |

### Pestaña Referencia
- Tabla de valores de umbrales
- Rutas de menú de la controladora
- Comandos ESC/SCU para lectura y cambio remoto
- Notas sobre errores comunes (sensores invertidos)

---

## 🌡️ Valores de Umbrales de Referencia Rápida

| Parámetro | Valor | Tipo |
|-----------|-------|------|
| Amb T H2  | 60°C  | Temperatura ambiental — alarma alta 2 |
| Amb T H1  | 55°C  | Temperatura ambiental — alarma alta 1 |
| Amb T L1  | -33°C | Temperatura ambiental — alarma baja   |
| Batt T H2 | 71°C  | Temperatura batería — desconexión     |
| Batt T H1 | 51°C  | Temperatura batería — alarma alta     |
| Batt T L1 | -21°C | Temperatura batería — alarma baja     |

---

## 🗂️ Archivos del Proyecto

```
enc-checklist/
├── index.html      ← App principal (toda la lógica aquí)
├── manifest.json   ← Configuración PWA para Android
├── sw.js           ← Service Worker (funcionamiento offline)
├── icon.svg        ← Ícono de la app
└── README.md       ← Este archivo
```

---

> Este boletín no reemplaza el manual de instalación vigente.  
> Documento de referencia: **1531-FCMC 101 385 Ues Rev. E**
