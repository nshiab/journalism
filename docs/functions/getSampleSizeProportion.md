[**Journalism v4.0.4**](../index.md)

***

[Journalism](../globals.md) / getSampleSizeProportion

# Function: getSampleSizeProportion()

> **getSampleSizeProportion**(`populationSize`, `confidenceLevel`, `marginOfError`): `number`

Defined in: [journalism-statistics/src/statistics/getSampleSizeProportion.ts:39](https://github.com/nshiab/journalism-statistics/blob/v1.5.13/src/statistics/getSampleSizeProportion.ts#L39)

Calculates the required sample size for estimating a population proportion with a specified confidence level and margin of error.

The function uses the finite population correction formula when the population size is known, which provides more accurate sample size calculations for smaller populations. It assumes a worst-case scenario proportion of 0.5 (50%) to ensure the calculated sample size is sufficient regardless of the actual population proportion.

**When to use this function:**
- Use when you want to estimate what percentage/proportion of a population has a certain characteristic
- When your outcome is categorical (yes/no, pass/fail, present/absent)
- When you need to answer questions like "What percentage of voters support this candidate?" or "What proportion of records contain errors?"
- When you don't know the actual proportion in advance (this function uses the conservative 50% assumption)

**Use `getSampleSizeMean` instead when:**
- You want to estimate an average value (mean) rather than a proportion
- Your data is continuous/numeric (income, temperature, test scores, etc.)
- You need to answer questions like "What's the average salary?" or "What's the mean test score?"

## Parameters

### populationSize

`number`

The size of the population from which the sample will be drawn. Used in the finite population correction formula for more accurate sample size calculations.

### confidenceLevel

`90` \| `95` \| `99`

The desired confidence level for the sample. Must be 90, 95, or 99. The higher the confidence level, the larger the returned sample size.

### marginOfError

`number`

The acceptable margin of error as a percentage (1-100). The smaller the margin of error, the larger the returned sample size.

## Returns

`number`

The minimum required sample size, rounded up to the nearest whole number.

## Examples

```ts
// A journalist has a dataset of 1,000 records and wants to know how many
// data points to manually double-check to ensure their analysis is accurate
const recordsToVerify = getSampleSizeProportion(1000, 95, 5);
console.log(`You need to manually verify ${recordsToVerify} records to be 95% confident in your analysis with a 5% margin of error`); // 278
```

```ts
// Example for survey planning
const requiredSample = getSampleSizeProportion(50000, 95, 4);
console.log(`For a city survey with 95% confidence and 4% margin of error, you need ${requiredSample} respondents.`); // 594
```
