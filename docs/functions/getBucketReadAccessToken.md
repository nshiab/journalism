[**Journalism v4.0.4**](../index.md)

***

[Journalism](../globals.md) / getBucketReadAccessToken

# Function: getBucketReadAccessToken()

> **getBucketReadAccessToken**(`options?`): `Promise`\<`string`\>

Defined in: [journalism-google/src/google/getBucketReadAccessToken.ts:30](https://github.com/nshiab/journalism-google/blob/v2.0.6/src/google/getBucketReadAccessToken.ts#L30)

Gets an OAuth bearer token for a client that reads from Google Cloud Storage.
The helper requests the Cloud Storage read-only scope. Application Default
Credentials may already have a different scope granted.

## Parameters

### options?

Google authentication options.

#### credentials?

`string` \| \{ `email`: `string`; `privateKey`: `string`; \}

A service-account JSON file path or an object with the service account’s `email` and `privateKey`. Defaults to Application Default Credentials.

#### project?

`string`

The Google Cloud project ID. Defaults to `BUCKET_PROJECT` when set.

## Returns

`Promise`\<`string`\>

The access token. Throws if Google does not return a token.

## Example

```ts
import { getBucketReadAccessToken } from "@nshiab/journalism-google";

const token = await getBucketReadAccessToken();
const response = await fetch("https://storage.googleapis.com/my-bucket/exports/data.parquet", {
  method: "HEAD",
  headers: { Authorization: `Bearer ${token}` },
});
if (!response.ok) throw new Error(`Cloud Storage request failed (${response.status}).`);
console.log(response.headers.get("content-length"));
```
