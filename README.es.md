# Idioma

[ENGLISH](README.md)  
SPANISH <- now

## Acerca de TEX.

TEX (Texture Encoded Xerography) es un formato de archivos creado y utilizado por nuestro motor de desarrollo (SRS Engine), el cuál es un software propietario. Está pensado para la manipulación de imagenes de texturas.

## Estructura del archivo

Los archivos TEX utilizan una cabecera con una tabla de entradas y una sección de metadatos. Sus campos permiten localizar los datos gráficos sin asumir que la imagen comienza en una posición fija.

- **Versión:** el primer entero de 32 bits identifica la versión del contenedor.
- **Cantidad de entradas:** se obtiene del segundo entero, restando una unidad.
- **Offset de metadatos:** un entero situado en `0x0C` indica dónde comienza la información descriptiva.
- **Tabla de entradas:** contiene pares de enteros: identificador de formato y offset de los datos correspondientes.

Los metadatos se almacenan como texto estructurado. Entre otros campos, incluyen `compressondisk` e `importfilepath`. El primero indica si el bloque gráfico está comprimido; el segundo aporta el nombre de origen de la textura.

## Bloque de imagen

Cada entrada apunta a un bloque que comienza con una secuencia de enteros de 32 bits:

| Campo | Significado |
|---|---|
| Formato | Codificación de los píxeles |
| Ancho / alto | Dimensiones de la imagen |
| Mipmaps | Cantidad declarada de niveles mipmap |
| Tamaño | Longitud del bloque de datos |

## Interpretación de píxeles

El identificador de formato determina cómo deben interpretarse los bytes recuperados. No todos los bloques contienen píxeles RGBA lineales: algunos usan componentes empaquetados y otros compresión por bloques.

| ID | Formato | Interpretación |
|---:|---|---|
| 0 | RGBA-8888 | Cuatro canales de 8 bits |
| 1 | RGB-888 | Tres canales de 8 bits |
| 3 | BGR-565 | Canales empaquetados en 16 bits |
| 4 | ABGR-4444 | Cuatro canales de 4 bits |
| 5 | DXT1 / BC1 | Compresión por bloques |
| 6 | DXT3 / BC2 | Compresión por bloques con alfa explícito |
| 7 | DXT5 / BC3 | Compresión por bloques con alfa interpolado |
| 8 | A8 | Canal de alfa de 8 bits |
| 9 | PVRTC2 | Compresión de textura PowerVR |

Esta clasificación se deduce de los identificadores y de la interpretación necesaria para obtener una imagen válida. En los formatos empaquetados, los bits se reorganizan en canales de color; en DXT y PVRTC se requiere una decodificación específica.

## Conversión a bitmap

El proceso conceptual que se usa para decodificar nuestro formato, básicamente es:

1. Leer la cabecera y localizar la tabla de entradas.
2. Obtener los metadatos y determinar si los datos están comprimidos.
3. Leer las dimensiones y el identificador de formato de cada imagen.
4. Descomprimir el bloque, si corresponde.
5. Decodificar los píxeles según su formato de origen.
6. Normalizar el resultado a una representación de bitmap compatible, normalmente **RGBA de 32 bits**, para visualizarlo o exportarlo.
