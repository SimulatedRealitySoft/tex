# Language

[SPANISH](README.es.md)  
English <- now

## About TEX

TEX (Texture Encoded Xerography) is a file format created and used by our development engine (SRS Engine), which is proprietary software. It is intended for texture image manipulation.

## File structure

TEX files use a header with an entry table and a metadata section. Their fields make it possible to locate the graphic data without assuming that the image starts at a fixed position.

- **Version:** the first 32-bit integer identifies the container version.
- **Number of entries:** obtained from the second integer, minus one.
- **Metadata offset:** an integer at `0x0C` indicates where the descriptive information begins.
- **Entry table:** contains pairs of integers: format identifier and offset of the corresponding data.

Metadata is stored as structured text. Among other fields, it includes `compressondisk` and `importfilepath`. The first indicates whether the graphics block is compressed; the second provides the texture’s source name.

## Image block

Each entry points to a block that begins with a sequence of 32-bit integers:

| Field | Meaning |
|---|---|
| Format | Pixel encoding |
| Width / height | Image dimensions |
| Mipmaps | Declared number of mipmap levels |
| Size | Length of the data block |

## Pixel interpretation

The format identifier determines how the retrieved bytes should be interpreted. Not all blocks contain linear RGBA pixels: some use packed components and others block compression.

| ID | Format | Interpretation |
|---:|---|---|
| 0 | RGBA-8888 | Four 8-bit channels |
| 1 | RGB-888 | Three 8-bit channels |
| 3 | BGR-565 | Channels packed into 16 bits |
| 4 | ABGR-4444 | Four 4-bit channels |
| 5 | DXT1 / BC1 | Block compression |
| 6 | DXT3 / BC2 | Block compression with explicit alpha |
| 7 | DXT5 / BC3 | Block compression with interpolated alpha |
| 8 | A8 | 8-bit alpha channel |
| 9 | PVRTC2 | PowerVR texture compression |

This classification is inferred from the identifiers and from the interpretation needed to obtain a valid image. In packed formats, the bits are rearranged into color channels; in DXT and PVRTC, a specific decoding process is required.

## Conversion to bitmap

The conceptual process used to decode our format is basically:

1. Read the header and locate the entry table.
2. Retrieve the metadata and determine whether the data is compressed.
3. Read the dimensions and format identifier of each image.
4. Decompress the block, if applicable.
5. Decode the pixels according to their source format.
6. Normalize the result to a compatible bitmap representation, usually **32-bit RGBA**, for viewing or exporting.
