[**Journalism v4.0.4**](../index.md)

***

[Journalism](../globals.md) / inBucket

# Function: inBucket()

> **inBucket**(`destination`, `options?`): `Promise`\<`boolean`\>

Defined in: [journalism-google/src/google/inBucket.ts:42](https://github.com/nshiab/journalism-google/blob/v2.0.5/src/google/inBucket.ts#L42)

Checks if a specified file exists within a Google Cloud Storage (GCS) bucket. This function provides a straightforward way to verify the presence of a file in your GCS infrastructure, which is useful for conditional operations, data validation, or status checks.

Authentication and bucket identification can be configured either through environment variables (`BUCKET_PROJECT` for the Google Cloud Project ID and `BUCKET_NAME` for the bucket name) or by passing them directly as options to the function. Options provided directly will take precedence over environment variables.

## Parameters

### destination

`string`

The full path to the file within the bucket (e.g., 'my-folder/my-file.txt').

### options?

Optional settings for configuring the GCS client.

#### bucket?

`string`

The name of the Google Cloud Storage bucket. If not provided, it defaults to the `BUCKET_NAME` environment variable.

#### credentials?

`string` \| \{ `email`: `string`; `privateKey`: `string`; \}

A service-account JSON file path or the service-account email and private key.

#### project?

`string`

Your Google Cloud Project ID. If not provided, it defaults to the `BUCKET_PROJECT` environment variable.

## Returns

`Promise`\<`boolean`\>

A Promise that resolves to `true` if the file exists in the bucket, and `false` otherwise.

## Examples

```ts
import { inBucket } from "@nshiab/journalism-google";

// Check if a file exists in the default Google Cloud Storage bucket (configured via environment variables).
const exists = await inBucket("remote/file.txt");
if (exists) {
  console.log("File exists in the bucket.");
} else {
  console.log("File does not exist in the bucket.");
}
```

```ts
// Check for a file's existence in a specified project and bucket, overriding environment variables.
const existsInSpecificBucket = await inBucket("remote/file.txt", {
 project: "my-gcp-project",
 bucket: "my-bucket-name"
});
if (existsInSpecificBucket) {
  console.log("File exists in the specified bucket.");
} else {
  console.log("File does not exist in the specified bucket.");
}
```
