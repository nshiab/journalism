[**Journalism v4.0.4**](../index.md)

***

[Journalism](../globals.md) / askGemini

# Function: askGemini()

> **askGemini**\<`ResponseValue`\>(`prompt`, `options?`): `Promise`\<\{ `durationMs`: `number`; `estimatedCost`: `number` \| `null`; `files`: `object`[]; `fromCache`: `boolean`; `model`: `string`; `outputTokenCount`: `number`; `prompt`: `string`; `promptTokenCount`: `number`; `response`: `ResponseValue`; `safetyEnabled`: `boolean`; `systemPrompt`: `string` \| `null`; `thinkingLevel`: `"minimal"` \| `"low"` \| `"medium"` \| `"high"` \| `null`; `thoughts`: `string` \| `null`; `thoughtsTokenCount`: `number`; `tokensPerSecond`: `number` \| `null`; `totalTokens`: `number`; `webSearch`: `boolean`; \}\>

Defined in: [journalism-ai/src/ai/askGemini.ts:182](https://github.com/nshiab/journalism-ai/blob/v3.0.11/src/ai/askGemini.ts#L182)

Interacts with Google's Gemini models to perform a wide range of tasks,
from answering questions to analyzing multimedia content.

**Authentication**: set `AI_KEY` (API key) or `AI_PROJECT` + `AI_LOCATION`
(Vertex AI) environment variables, or pass credentials directly via options.
The Gemini Developer API defaults to `v1`.

**Caching**: the original model response is saved in `.journalism-cache`
before `processResponse` runs. The callback also runs on cache hits. If it
throws or rejects, the error propagates and the original response stays cached.
Explicit Vertex AI service accounts use separate cache entries per account and deployment.
Set `cache: false` to disable caching.

**File handling**: pass files via `files: [{ path, type }]`. Attach local files,
`gs://` Cloud Storage URIs, or publicly accessible HTTP(S) URLs. Use
`type: "video"` for YouTube URLs. For YouTube URLs and other video files,
you can set `videoMetadata` with `startOffset`, `endOffset`, and `fps`.

**Web Search Grounding**: set `webSearch: true` to let the model search the
web in real time (extra API cost).

**Cost estimates**: `estimatedCost` uses regular global USD list rates for
supported models, including for reasoning tokens. Those rates apply to the
estimate during promotions. Cached responses retain their original estimate.

Thinking defaults to `"low"` when neither thinking option is supplied.
If the call fails with a thinking configuration error, pass a supported
`thinkingLevel` or `thinkingBudget` for your model.

Safety filters are on by default (`true`) but off when using Vertex AI
(`false`); override with `safetyEnabled`.

## Type Parameters

### ResponseValue

`ResponseValue` = `unknown`

The type of `result.response`. Inferred from `processResponse` when provided and defaults to `unknown`.

## Parameters

### prompt

`string`

The primary text prompt.

### options?

#### apiKey?

`string`

API key; defaults to `AI_KEY` env var.

#### cache?

`boolean`

Cache the original model response before calling `processResponse`. Defaults to true.

#### credentials?

`string` \| \{ `email`: `string`; `privateKey`: `string`; \}

Selects Vertex AI using a service-account JSON file path or email and private key.
Requires a project and location, either in the options or in the environment.
Cannot be combined with `apiKey` or `vertex: false`.

#### files?

`object`[]

Files to send alongside the prompt, in order. Each entry has a `path` (local path, `gs://` URI, or HTTP(S) URL) and a `type` (`"image"`, `"video"`, `"audio"`, `"pdf"`, or `"text"`). For YouTube URLs and other video files, you can set `videoMetadata` with `startOffset`, `endOffset`, and `fps`. All files are appended as separate content parts after the prompt.

#### geminiParameters?

`Partial`\<`GenerateContentParameters`\>

Extra params merged into `generateContent` and included in the cache key. Requests with a custom fetch implementation or callable tools bypass the cache.

#### location?

`string`

GCP location; defaults to `AI_LOCATION` env var.

#### model?

`string`

Model name; defaults to `AI_MODEL` env var.

#### processResponse?

(`response`) => `ResponseValue` \| `Promise`\<`ResponseValue`\>

Transform or validate the model response on every call, including cache hits. Callback failures leave the original response cached.

#### project?

`string`

GCP project ID; defaults to `AI_PROJECT` env var.

#### safetyEnabled?

`boolean`

Override safety filter defaults; this library requires `true` with API-key authentication.

#### scheduleRequest?

(`send`) => `Promise`\<`Response`\>

Schedules each model HTTP attempt after request preparation and authentication.
Call the supplied function to send the request and return its response.
Cache hits bypass the scheduler. The SDK's HTTP timeout includes time waiting to send.

#### schemaJson?

`unknown`

Zod JSON schema for structured output.

#### systemPrompt?

`string`

Optional system prompt.

#### temperature?

`number`

Sampling temperature sent to Gemini.

#### thinkingBudget?

`number`

Reasoning token budget for models that accept budgets. Use `0` to disable thinking where supported, `-1` for a dynamic budget, or a positive number for a fixed budget. An explicit `thinkingLevel` takes precedence.

#### thinkingLevel?

`"minimal"` \| `"low"` \| `"medium"` \| `"high"`

Use `"minimal"`, `"low"`, `"medium"`, or `"high"` as supported by the model. Defaults to `"low"` when no budget is supplied. Set a level explicitly to request thought summaries.

#### vertex?

`boolean`

Use Vertex AI authentication.

#### webSearch?

`boolean`

Enable web search grounding (extra cost).

## Returns

`Promise`\<\{ `durationMs`: `number`; `estimatedCost`: `number` \| `null`; `files`: `object`[]; `fromCache`: `boolean`; `model`: `string`; `outputTokenCount`: `number`; `prompt`: `string`; `promptTokenCount`: `number`; `response`: `ResponseValue`; `safetyEnabled`: `boolean`; `systemPrompt`: `string` \| `null`; `thinkingLevel`: `"minimal"` \| `"low"` \| `"medium"` \| `"high"` \| `null`; `thoughts`: `string` \| `null`; `thoughtsTokenCount`: `number`; `tokensPerSecond`: `number` \| `null`; `totalTokens`: `number`; `webSearch`: `boolean`; \}\>

## Examples

```ts
const result = await askGemini("What is the capital of France?");
console.log(result.response); // "Paris"
```

```ts
// Pass credentials directly.
const response = await askGemini("What is the capital of France?", {
  apiKey: "your_api_key",
  model: "gemini-3.5-flash",
});

// Vertex AI.
const vertexResponse = await askGemini("What is the capital of France?", {
  vertex: true,
  model: "gemini-3.5-flash",
  project: "your_project_id",
  location: "us-central1",
  credentials: "./vertex-service-account.json",
});
```

```ts
// Web search grounding.
const factCheck = await askGemini(
  `Verify: "Renewable energy now accounts for over 30% of global electricity generation."`,
  { webSearch: true },
);
```

```ts
// Structured JSON output with a Zod schema.
import * as z from "zod";
const schema = z.toJSONSchema(z.array(z.object({ name: z.string(), age: z.number() })));
await askGemini("Give me 10 random people.", { schemaJson: schema });
```

```ts
// Analyse a local image.
const info = await askGemini("Describe this image.", {
  files: [{ path: "./photo.jpg", type: "image" }],
});
```

```ts
// Analyse a file stored in Google Cloud Storage.
const result = await askGemini("Summarize this document.", {
  files: [{ path: "gs://my-bucket/report.pdf", type: "pdf" }],
  vertex: true,
  project: "my-gcp-project",
  location: "us-central1",
});
```

```ts
// Analyze the first five seconds of a public YouTube video.
// At 0.5 fps, Gemini samples one frame every two seconds.
const result = await askGemini("Describe what happens in this clip.", {
  files: [{
    path: "https://www.youtube.com/watch?v=0cBh_LwbkfE",
    type: "video",
    videoMetadata: { startOffset: "0s", endOffset: "5s", fps: 0.5 },
  }],
});
console.log(result.response);
```

```ts
// Access token usage and estimated cost directly from the response.
const result = await askGemini("What is the capital of France?");
console.log(result.response); // "Paris"
console.log(`${result.totalTokens} tokens, $${result.estimatedCost}`);
```

```ts
const result = await askGemini("Summarize these notes.", {
  scheduleRequest: async (send) => {
    await new Promise((resolve) => setTimeout(resolve, 250));
    return send();
  },
});
console.log(result.response);
```
