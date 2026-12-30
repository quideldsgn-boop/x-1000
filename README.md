# X-1000 para Apple Silicon

Esta rama mantiene la adaptación como parche sobre el código de Manoel Rodrigues. Añade un perfil para el MPD218, un botón STOP, selección de archivos con AppKit, ajuste para Retina y una receta de compilación ARM64 con Ableton Link.

## Instalar desde esta rama

En Terminal, con las herramientas de desarrollo de Apple y [Homebrew](https://brew.sh) disponibles, ejecuta una vez en una carpeta nueva

```bash
git clone --single-branch --branch mac-m1 https://github.com/quideldsgn-boop/x-1000.git X1000-Mac
cd X1000-Mac
git apply --check mac-m1.patch && git apply mac-m1.patch && bash Compilar.command
```

La compilación descarga dependencias, ejecuta las pruebas y muestra la app en Finder si todo sale bien. Para recompilar en esa carpeta basta con ejecutar `bash Compilar.command`. Los cambios locales del parche son intencionales.

Revisa [LEEME.md](LEEME.md) para el mapa MIDI. Usa tus propios samples. La aplicación reproduce rolls en paralelo y no procesa el master de Serato.

## Créditos

Adaptación experimental de [X-1000 de Manoel Rodrigues](https://github.com/manoelpiovesan/x-1000) bajo [GPL-3.0](LICENSE). Mantiene el proyecto original como base de la rama.
