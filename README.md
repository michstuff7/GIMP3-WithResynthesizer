# GIMP3-WithResynthesizer
AppImage de GIMP 3.2 con los plugin Resynthesizer integrados

-------------------------

## ¿Por qué?

Me gustan mucho los plugins de Resynthesizer, pero instalarlos en Linux con Flatpak implica ocupar bastante espacio, algo poco práctico hoy en día (al menos para mí). Por eso preparé una solución **fácil, cómoda, rápida y portable**: un AppImage que ya los trae integrados.

Usé el AppImage de **ivan-hc** como base, extraje los plugins del Flatpak del proyecto original de Resynthesizer y volví a empaquetar todo en el AppImage final con los plugins incluidos.


## 📥 Descarga

Descarga el `.AppImage` desde la sección de **Releases**:

👉 [Descargar la última versión](https://github.com/michstuff7/GIMP3-WithResynthesizer/releases/latest)

-------------------------

## 🚀 Modo de uso

1. Descarga el `.AppImage` del release.
2. Dale permisos de ejecución:

   ```bash
   chmod +x ./*.AppImage
   
una vez dado permiso de ejecucion basta con darle doble click

-------------------------

El proceso fue hecho en Linux Mint 22.3 kernel 7.0.0-44, pero deberia funcionar en cualquier distro (Ubuntu, Fedora, Arch, openSUSE, Debian, CentOS, etc.) de manera normal, los unicos requisitos son FUSE y glibc.

-------------------------

## Compatibilidad

El proceso se realizó en Linux Mint 22.3 (kernel 7.0.0-44), pero debería funcionar en cualquier distribución (Ubuntu, Fedora, Arch, openSUSE, Debian, CentOS, etc.). Los únicos requisitos son FUSE y glibc.

## Licencia

Este proyecto distribuye GIMP y Resynthesizer, ambos bajo GNU General Public License v3.0 o posterior (GPL-3.0-or-later). Consulta el archivo LICENSE para el texto completo.

El código fuente de GIMP y Resynthesizer está disponible en sus respectivos repositorios oficiales

## Créditos

- GIMP: https://www.gimp.org/
- Resynthesizer: https://github.com/bootchk/resynthesizer
- ivan-hc: https://github.com/ivan-hc/GIMP-appimage
- appimagetool: https://github.com/AppImage/appimagetool
- TikTok (siganme uwu): https://www.tiktok.com/@michstuff7


