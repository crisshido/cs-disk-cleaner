# CS Disk Cleaner

![image](./csdc-screenshot.png)

> **macOS disk cleaner** — scan, inspect, and delete heavy folders across all your volumes.  
> **Limpiador de disco para macOS** — escanea, inspecciona y elimina carpetas pesadas en todos tus volúmenes.

[Download CS Disk Cleaner](https://github.com/crisshido/cs-disk-cleaner/releases/download/v.1.0.0/CS-Disk-Cleaner-1.0.0.pkg)

[![GitHub release](https://img.shields.io/github/v/release/crisshido/cs-disk-cleaner?label=version)](https://github.com/crisshido/cs-disk-cleaner/releases)
[![Platform](https://img.shields.io/badge/platform-macOS%2013%2B-lightgrey)](https://github.com/crisshido/cs-disk-cleaner)
[![License](https://img.shields.io/badge/license-All%20rights%20reserved-lightgrey)](https://github.com/crisshido/cs-disk-cleaner)
[![Ko-fi](https://img.shields.io/badge/donate-Ko--fi-ff5f5f)](https://ko-fi.com/crishido)

---

## Translation: English

### What is it?

CS Disk Cleaner is a native macOS SwiftUI app that helps you find and remove the folders eating up your disk space — caches, Xcode derived data, node_modules, Docker layers, simulator images, and more. It scans your internal disk and any mounted external volumes, groups results by volume, and lets you delete selected folders permanently.

### Features

- **Multi-volume scan** — scans your home directory and all mounted volumes under `/Volumes`
- **Expandable folder tree** — drill down into any folder to inspect sub-folders before deleting
- **Open in Finder** — reveal any folder in Finder with one click
- **Smart icons** — folders are categorised (Development, Library, User) with context-aware icons
- **Multi-select deletion** — select any combination of folders across volumes and delete them in one go, with a confirmation dialog showing exactly what will be removed and how much space will be freed
- **Stop scan** — cancel a running scan at any time; partial results are preserved
- **Light / Dark / Auto theme** — follows the system or lets you override
- **Bilingual UI** — full Spanish and English interface, switchable at runtime
- **No internet access** — the app makes no network requests; your data never leaves your machine

### Requirements

| Requirement | Version |
|-------------|---------|
| macOS | 13.0 Ventura or later |
| Architecture | Apple Silicon (arm64) |

### Download & Install

1. Download `CS-Disk-Cleaner-**.pkg` from the [Releases page](https://github.com/crisshido/cs-disk-cleaner/releases/download/v.1.0.0/CS-Disk-Cleaner-1.0.0.pkg).
2. Double-click the `.pkg` file to open the installer wizard.
3. **Allow the installer to run:**
   - macOS will show a warning because the app is not notarized by Apple.
   - Open **System Settings → Privacy & Security**.
   - Make sure **"App Store and identified developers"** is selected under "Allow applications downloaded from".
   - Scroll down and click **Open Anyway** next to the CS Disk Cleaner message.
   - Confirm by clicking **Open** in the dialog that appears.
4. Follow the installer steps — the app is placed in `/Applications` automatically.
5. Open **CS Disk Cleaner** from Launchpad or `/Applications`.

> **Note:** These steps are only required once. After the first approval, the app opens normally like any other application.

### Disk access permissions

When scanning, macOS will prompt for access to specific folders. Grant or deny each request at your discretion. You can review and revoke permissions later in **System Settings → Privacy & Security → Files and Folders**.

### ⚠️ Important

Deleted files are **permanently removed** — they do not go to the Trash. Always review the confirmation dialog carefully before confirming a deletion.

### Support the project

If CS Disk Cleaner saved you some space (and some time), consider buying me a coffee ☕

**[ko-fi.com/crishido](https://ko-fi.com/crishido)**

---

## Traducción: Español

### ¿Qué es?

CS Disk Cleaner es una aplicación nativa para macOS construida con SwiftUI que te ayuda a encontrar y eliminar las carpetas que están ocupando espacio en tu disco — cachés, datos derivados de Xcode, node_modules, capas de Docker, imágenes de simuladores, y más. Escanea tu disco interno y cualquier volumen externo montado, agrupa los resultados por volumen y te permite eliminar las carpetas seleccionadas de forma permanente.

### Características

- **Escaneo multi-volumen** — escanea tu directorio de usuario y todos los volúmenes montados en `/Volumes`
- **Árbol de carpetas expandible** — explora cualquier carpeta para inspeccionar subcarpetas antes de eliminar
- **Abrir en Finder** — revela cualquier carpeta en Finder con un clic
- **Íconos inteligentes** — las carpetas se categorizan (Desarrollo, Library, Usuario) con íconos contextuales
- **Eliminación de selección múltiple** — selecciona cualquier combinación de carpetas entre volúmenes y elimínalas de una sola vez, con un diálogo de confirmación que muestra exactamente qué se eliminará y cuánto espacio se liberará
- **Detener escaneo** — cancela un escaneo en curso en cualquier momento; los resultados parciales se conservan
- **Tema claro / oscuro / automático** — sigue el sistema o permite sobreescribirlo
- **Interfaz bilingüe** — interfaz completa en español e inglés, cambiable en tiempo de ejecución
- **Sin acceso a internet** — la aplicación no realiza solicitudes de red; tus datos nunca salen de tu equipo

### Requisitos

| Requisito | Versión |
|-----------|---------|
| macOS | 13.0 Ventura o posterior |
| Arquitectura | Apple Silicon (arm64) |

### Descarga e instalación

1. Descarga `CS-Disk-Cleaner-**.pkg` desde la [página de Releases](https://github.com/crisshido/cs-disk-cleaner/releases/download/v.1.0.0/CS-Disk-Cleaner-1.0.0.pkg).
2. Haz doble clic en el `.pkg` para abrir el asistente de instalación.
3. **Permite que el instalador se ejecute:**
   - macOS mostrará una advertencia porque la app no está notarizada por Apple.
   - Abre **Configuración del sistema → Privacidad y seguridad**.
   - Asegúrate de tener seleccionada la opción **"App Store y desarrolladores identificados"** en el apartado "Permitir aplicaciones descargadas de".
   - Desplázate hacia abajo y haz clic en **Abrir de todas formas** junto al mensaje de CS Disk Cleaner.
   - Confirma haciendo clic en **Abrir** en el diálogo que aparece.
4. Sigue los pasos del instalador — la app se coloca en `/Applications` automáticamente.
5. Abre **CS Disk Cleaner** desde el Launchpad o desde `/Applications`.

> **Nota:** Estos pasos solo son necesarios una vez. Después de la primera aprobación, la app se abre normalmente como cualquier otra aplicación.

### Permisos de acceso al disco

Al escanear, macOS solicitará acceso a carpetas específicas. Otorga o deniega cada solicitud según tu criterio. Puedes revisar y revocar los permisos más tarde en **Configuración del sistema → Privacidad y seguridad → Archivos y carpetas**.

### ⚠️ Importante

Los archivos eliminados se **borran permanentemente** — no van a la Papelera. Revisa siempre el diálogo de confirmación con cuidado antes de confirmar una eliminación.

### Apoya el proyecto

Si CS Disk Cleaner te ahorró espacio (y tiempo), considera invitarme un café ☕

**[ko-fi.com/crishido](https://ko-fi.com/crishido)**

---

## Project info / Información del proyecto

| | |
|---|---|
| Author / Autor | Cristian Jimenez |
| Repository / Repositorio | [github.com/crisshido/cs-disk-cleaner](https://github.com/crisshido/cs-disk-cleaner) |
| Version / Versión | 1.0.0 |
| License / Licencia | © 2026 Cristian Jimenez. All rights reserved. |
| Donate / Donar | [ko-fi.com/crishido](https://ko-fi.com/crishido) |
