# Albania en el camino hacia la UE · Atlas web

Atlas interactivo (ES · EN · FR · RO · IT) del trabajo de *Economía de la Unión Europea*, Máster en Estudios de la UE, Universidad de Salamanca.

Autores: **Ernesto Delgado Jordán** y **Sasha Sanchez**.

Web: https://albania-hacia-la-ue.github.io/ (GitHub Pages, rama `main`).

## Contenido

| Sección | Qué muestra |
|---|---|
| Territorio, Mapa | Relieve, paisajes y concentración de la población y el PIB |
| 3D | Mapa 3D de Albania con columnas por prefectura y maqueta de Tirana (OpenStreetMap) |
| Galería | Figuras del trabajo escrito |
| Indicadores, Turismo, Comparar | Indicadores nacionales y comparación con los Balcanes Occidentales y la UE-27 |
| Simulador | Escenarios de convergencia del PIB per cápita en PPA (Eurostat tec00114) |
| Cronología, Adhesión | Hitos del proceso con su documento oficial y evaluación de la Comisión |
| Conclusiones | Ideas finales |
| ¿Quieres saber más? | Documentos oficiales recomendados |

## Estructura

- `index.html`: toda la web (HTML, estilos, código y los textos en los cinco idiomas).
- `data/tirana.json`: edificios, calles y árboles de la maqueta de Tirana (© colaboradores de OpenStreetMap, ODbL).
- `data/dem.bin`: modelo de elevación del mapa 3D (SRTM y ETOPO1).
- `img/`: figuras (`.webp`, con miniatura `_t.webp`), iconos e imagen para redes.
- `video/`: animación de entrada (horizontal y vertical).

Librerías externas: three.js r128, OrbitControls y Leaflet 1.9.4 (cdnjs y jsDelivr).

## Actualizar los datos

Las cifras están en el propio `index.html`, cada una con su fuente y año:

- Comparador: constante `CI` (valores por país y campo `src`).
- Simulador: constantes `CVH` (serie de Albania), `CVBG`, `CVSP` (nivel de España, 92) y `CVP` (escenarios).
- Cronología: constante `MSDOC` (documento oficial de cada hito) y `RCD` (fechas de España 1977-1986 y de Albania para «¿Cuánto tardó España?»).
- Diáspora: constantes `DIA` (nacidos en Albania por país de residencia, ONU DESA International Migrant Stock 2024), `DIA_HIST` (1990-2024) y `DIA_RES` (población residente, INSTAT 1-1-2025).

Al cambiar un dato hay que actualizar también su año en `src`.

## Idiomas

Los textos están en objetos por idioma (`I.es`, `I.en`, `I.fr`, `I.ro`, `I.it` y otros como `CVT`, `VD`). Cualquier texto nuevo debe añadirse en los cinco.

## Decoración de temporada

Del 1 de diciembre al 7 de enero se activa la decoración navideña (`window.XMAS`). Se puede forzar con `?navidad=1` o desactivar con `?navidad=0`.
