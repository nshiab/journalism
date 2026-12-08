[**Journalism v4.0.3**](../index.md)

***

[Journalism](../globals.md) / getHtmlTable

# Function: getHtmlTable()

> **getHtmlTable**(`urlOrHtml`, `options?`): `Promise`\<`Record`\<`string`, `string`\>[]\>

Defined in: [journalism-web-scraping/src/web-scraping/getHtmlTable.ts:43](https://github.com/nshiab/journalism-web-scraping/blob/v2.0.12/src/web-scraping/getHtmlTable.ts#L43)

Extracts tabular data from an HTML table from a given URL or an HTML string and returns it as an array of objects. This function is particularly useful for scraping structured data from web pages.

If the page uses JavaScript to render the table, you should fetch the HTML first using a tool like Playwright or Puppeteer and then pass the HTML string to this function.

## Parameters

### urlOrHtml

`string`

The URL of the web page containing the HTML table or the HTML string itself.

### options?

An optional object to specify how to locate the table.

#### index?

`number`

The 0-based index of the table to select if multiple tables match the `selector`. Defaults to `0`.

#### selector?

`string`

A CSS selector string to identify the target table on the page. If not provided, the function will look for the first `<table>` element.

## Returns

`Promise`\<`Record`\<`string`, `string`\>[]\>

A Promise that resolves to an array of objects representing the table data, where each row is an object with column headers as keys.

## Examples

```ts
// Extract data from the first table on a page via URL
const data = await getHtmlTable("https://example.com/data");
console.log(data[0]); // Accessing data from the first row
```

```ts
// Extract data from a specific table using a selector and index
// This parses the fourth table with the class name 'data-table'.
const specificTableData = await getHtmlTable("https://example.com/data", {
  selector: ".data-table",
  index: 3
});
console.table(specificTableData);
```

```ts
// Extract data from an HTML string
const html = "<table><tr><th>Header</th></tr><tr><td>Data</td></tr></table>";
const dataFromHtml = await getHtmlTable(html);
console.log(dataFromHtml);
```
