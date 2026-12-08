[**Journalism v4.0.3**](../index.md)

***

[Journalism](../globals.md) / getGeoTiffDetails

# Function: getGeoTiffDetails()

> **getGeoTiffDetails**(`path`): `Promise`\<\{ `bbox`: `number`[]; `bboxHeight`: `number`; `bboxWidth`: `number`; `image`: `GeoTIFFImage`; `pixelHeight`: `number`; `pixelWidth`: `number`; \}\>

Defined in: [journalism-geo/src/geo/getGeoTiffDetails.ts:29](https://github.com/nshiab/journalism-geo/blob/v1.0.30/src/geo/getGeoTiffDetails.ts#L29)

Extracts detailed information from a GeoTIFF file, which can then be used with the `getGeoTiffValues` function.
The image reads pixels from disk on demand. Keep the source file at its original
location and unchanged until you finish reading pixels.

## Parameters

### path

`string`

Path to the GeoTIFF file. Relative paths are resolved when called.

## Returns

`Promise`\<\{ `bbox`: `number`[]; `bboxHeight`: `number`; `bboxWidth`: `number`; `image`: `GeoTIFFImage`; `pixelHeight`: `number`; `pixelWidth`: `number`; \}\>

A Promise that resolves to an object containing the GeoTIFF image, bounding box, pixel dimensions, and bounding box dimensions.

## Examples

```ts
// Basic usage
const geoTiffDetails = await getGeoTiffDetails("./some-file.tif")
console.log(geoTiffDetails.bbox) // [ -73.8, 45.4, -73.5, 45.6 ]
```

```ts
// Using the output with `getGeoTiffValues`

const geoTiffDetails = await getGeoTiffDetails("./some-file.tif")
const value = await getGeoTiffValues(45.50, -73.57, geoTiffDetails)
console.log(value) // 255
```
