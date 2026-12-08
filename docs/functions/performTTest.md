[**Journalism v4.0.4**](../index.md)

***

[Journalism](../globals.md) / performTTest

# Function: performTTest()

> **performTTest**\<`T`\>(`sampleData`, `variableKey`, `hypothesizedMean`, `options?`): `object`

Defined in: [journalism-statistics/src/statistics/performTTest.ts:136](https://github.com/nshiab/journalism-statistics/blob/v1.5.13/src/statistics/performTTest.ts#L136)

Performs a one-sample t-test for independent means to determine if a sample mean is significantly different from a hypothesized population mean.

The function compares the mean of a sample against a hypothesized population mean when the population standard deviation is unknown. This is the most common scenario in real-world statistical analysis where we only have sample data and need to estimate the population parameters. This is a test for **independent means** (sample vs population), not related/paired samples.

**When to use this function:**
- Use when you have sample data and want to test if the sample mean differs significantly from a known or hypothesized value
- When the population standard deviation is unknown (most common case)
- When data is approximately normally distributed OR when you have a large sample size (n ≥ 30-50)
- **Robustness to non-normality**: Due to the Central Limit Theorem, the t-test becomes robust to violations of normality as sample size increases. For large samples (n ≥ 30-50), the sampling distribution of the mean approaches normality even if the underlying data is not normally distributed
- **Small samples (n < 30)**: Normality assumption is more critical. Consider checking for normality or using non-parametric alternatives (like Wilcoxon signed-rank test) if data is heavily skewed or has extreme outliers
- For independent observations (not paired or matched data)

**Test types:**
- **"two-tailed"** (default): Tests if sample mean is significantly different (higher OR lower) than hypothesized mean
- **"left-tailed"**: Tests if sample mean is significantly lower than hypothesized mean
- **"right-tailed"**: Tests if sample mean is significantly higher than hypothesized mean

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `unknown`\>

## Parameters

### sampleData

`T`[]

An array of objects representing the sample data. Each object must contain the specified key with numeric values.

### variableKey

keyof `T`

The key in each data object that contains the numeric values to analyze for the statistical test.

### hypothesizedMean

`number`

The hypothesized population mean to test against (null hypothesis value).

### options?

Optional configuration object.

#### tail?

`"two-tailed"` \| `"left-tailed"` \| `"right-tailed"`

The type of test to perform: "two-tailed" (default), "left-tailed", or "right-tailed".

## Returns

`object`

An object containing comprehensive test results including sample statistics, degrees of freedom, t-statistic, and p-value.

### degreesOfFreedom

> **degreesOfFreedom**: `number`

### hypothesizedMean

> **hypothesizedMean**: `number`

### pValue

> **pValue**: `number`

### sampleMean

> **sampleMean**: `number`

### sampleSize

> **sampleSize**: `number`

### sampleStdDev

> **sampleStdDev**: `number`

### sampleVariance

> **sampleVariance**: `number`

### tStatistic

> **tStatistic**: `number`

## Examples

```ts
// A journalist investigating if basketball players in a local league
// score significantly different from the national average of 10 points per game
const localPlayers = [
  { player_id: 1, name: "John", points_per_game: 15 },
  { player_id: 2, name: "Sarah", points_per_game: 12 },
  { player_id: 3, name: "Mike", points_per_game: 18 },
  { player_id: 4, name: "Lisa", points_per_game: 14 },
  { player_id: 5, name: "Tom", points_per_game: 16 },
  { player_id: 6, name: "Anna", points_per_game: 13 },
];

const nationalAverage = 10; // Known population mean

const result = performTTest(localPlayers, "points_per_game", nationalAverage);
console.log(`Sample mean: ${result.sampleMean.toFixed(2)} points per game`);
console.log(`T-statistic: ${result.tStatistic.toFixed(3)}`);
console.log(`P-value: ${result.pValue.toFixed(4)}`);

if (result.pValue < 0.05) {
  console.log("Local players score significantly different from national average");
} else {
  console.log("Local players' scoring is consistent with national average");
}
```

```ts
// Testing if a new training program improves performance (right-tailed test)
const trainingResults = [
  { athlete_id: 1, improvement_score: 8.5 },
  { athlete_id: 2, improvement_score: 12.3 },
  { athlete_id: 3, improvement_score: 6.7 },
  { athlete_id: 4, improvement_score: 15.2 },
  { athlete_id: 5, improvement_score: 9.8 },
];

const expectedImprovement = 5; // Null hypothesis: no significant improvement

const testResult = performTTest(
  trainingResults,
  "improvement_score",
  expectedImprovement,
  { tail: "right-tailed" }
);

console.log(`Sample mean improvement: ${testResult.sampleMean.toFixed(2)}`);
if (testResult.pValue < 0.05) {
  console.log("Training program shows significant improvement!");
} else {
  console.log("Training program doesn't show significant improvement");
}
```
