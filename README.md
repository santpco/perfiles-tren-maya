# Perfiles del Tren Maya

Web para hacer perfiles de altitud de los tramos del Tren Maya (México).

- Web publicada: https://santpco.github.io/perfiles-tren-maya/
- Proyecto personal y extraoficial. Los datos son orientativos.
- Misma base que [perfiles-lineas](https://github.com/santpco/perfiles-lineas).

## Qué hace

- **Línea:** escribe el número de tramo (1 a 7) y la web hace el perfil.
- **Entre estaciones:** eliges origen y destino; puede unir varios tramos.
- **Manual:** pulsas puntos en el mapa.
- Exporta PNG y CSV.

## Fuentes

- Trazado, túneles, puentes y estaciones: OpenStreetMap (relaciones «Tren Maya tramo 1…7»).
- Altitud: Open-Meteo, Copernicus DEM GLO-90.

## Ficheros

- `index.html`: toda la web.
- `perfiles-tren-maya.json`: perfiles ya calculados de los 7 tramos.
