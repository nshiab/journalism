[**Journalism v4.0.4**](../index.md)

***

[Journalism](../globals.md) / downloadFile

# Function: downloadFile()

> **downloadFile**(`url`, `filePath`): `Promise`\<`void`\>

Defined in: [journalism-web-scraping/src/web-scraping/downloadFile.ts:30](https://github.com/nshiab/journalism-web-scraping/blob/v2.0.12/src/web-scraping/downloadFile.ts#L30)

Downloads a file from a given URL and saves it to a specified local path. This function is useful for programmatically fetching resources from the web, such as datasets, images, or documents.

The function uses streams for efficient handling of potentially large files, ensuring that the entire file does not need to be loaded into memory at once.

## Parameters

### url

`string`

The URL of the file to download. This should be a complete and valid URL (e.g., 'https://example.com/data.zip').

### filePath

`string`

The absolute or relative local path where the downloaded file should be saved (e.g., './downloads/report.pdf').

## Returns

`Promise`\<`void`\>

## Examples

```ts
// Basic usage: Download a CSV file.
await downloadFile("https://example.com/data.csv", "./data/downloaded_data.csv");
console.log("CSV file downloaded successfully!");
```

```ts
// Download an image file.
await downloadFile("https://www.example.com/image.jpg", "./images/downloaded_image.jpg");
console.log("Image downloaded successfully!");
```
