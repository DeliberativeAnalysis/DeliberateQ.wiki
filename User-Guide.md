## Introduction
TODO

## Example with a sample study
TODO

## Input data
TODO link to src/main/resources/studies and explain format

## Configuring
### Correlation Coefficient
By default DeliberateQ uses Spearman's correlation coefficient. To specify another type, add a system property on startup:

```bash
java deliberate-q.jar -Dcc=PEARSONS
```
Valid values for the `cc` option are `PEARSONS`, `SPEARMANS`, `CONCORDANCE`.
