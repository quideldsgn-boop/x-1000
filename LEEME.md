# X-1000 para Mac · versión experimental M1

Adaptación del sampler X-1000 de Manoel Rodrigues, GPL-3.0. Este paquete contiene código fuente y una receta de compilación local. Los rolls se sincronizan por Ableton Link. No requiere Ableton Live ni captura el audio de Serato. Pitch y filtro afectan solo al sample.

## Crear la aplicación

1. Usa un Mac Apple Silicon con macOS actualizado, las herramientas de desarrollo de Apple y [Homebrew](https://brew.sh). Si faltan las herramientas, ejecuta `xcode-select --install` en Terminal.
2. Descomprime el ZIP. En Terminal escribe `bash ` con un espacio al final, arrastra el archivo Compilar.command a la ventana y pulsa Intro.
3. El script instala dependencias de desarrollo con Homebrew, descarga ImGui, Ableton Link y miniaudio desde GitHub, compila con dos procesos, ejecuta las pruebas y firma localmente la aplicación. Requiere internet y espacio en disco. No requiere acceso a tu cuenta de GitHub.
4. Si termina correctamente, Finder mostrará build-m1/X-1000.app. La app usa bibliotecas locales de Homebrew. No está notarizada ni empaquetada para distribuirse como binario independiente.
5. Sigue mac/VERIFICACION.md para la prueba de audio. Importa tus propios samples. No se incluyen grabaciones de terceros.

## Perfil inicial del Akai

Conecta el MPD218 antes del arranque. El perfil propuesto espera canal MIDI 1, notas consecutivas y CC absolutos. Los programas del Akai pueden variar. El modo MIDI Learn permite cambiar las asignaciones sin modificar el dispositivo. El número de nota es la referencia para asignar cada pad.

| Pads | Notas MIDI | Funciones en orden |
|---|---|---|
| 1 a 4 | 36 a 39 | Rolls de 1/8, 1/4, 1/2 y 1 beat |
| 5 a 8 | 40 a 43 | Roll de 2 beats, STOP, sample anterior, siguiente |
| 9 a 12 | 44 a 47 | Cuantización, TAP, nudge atrás, nudge adelante |
| 13 a 16 | 48 a 51 | Libres |

Las perillas usan CC 3 para pitch, CC 9 para filtro y CC 12 para nivel del sampler. Pulsa de nuevo el mismo roll para detenerlo o usa STOP. El volumen inicial es 25 %. Los valores y samples se guardan en ~/Library/Application Support/X-1000 Mac/. Para recuperar el perfil inicial cierra X-1000 y mueve xpad_config.json a otra carpeta.

## Procedencia y pruebas

Base [manoelpiovesan/x-1000](https://github.com/manoelpiovesan/x-1000/tree/aeecf197cfce578da9f9719c6a33b5bf7dd12aaf) en la revisión aeecf197cfce578da9f9719c6a33b5bf7dd12aaf. Cambios del 29 de diciembre de 2026 bajo GPL-3.0. El README original corresponde al proyecto de origen. La carpeta contiene los fuentes y pruebas, sin dependencias vendorizadas. Compilar.command obtiene las dependencias externas. mac-m1.patch incluye los cambios para aplicar con git apply en la revisión de origen. El workflow mac.yml permite verificar manualmente la compilación en GitHub Actions.

Se comprobaron en Linux las pruebas originales con reloj simulado, la persistencia y unicidad del perfil y la sintaxis de las unidades C++ portables. Quedan por probar AppKit, Core MIDI, el enlace real con Serato y el audio compartido con la DDJ-GRV6 en macOS.
