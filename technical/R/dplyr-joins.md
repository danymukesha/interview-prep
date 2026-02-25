# dplyr Joins

## Question
Explain the different types of joins in dplyr.

## Answer
- inner_join()
- left_join()
- right_join()
- full_join()

## Example code

```r
library(dplyr)

left_join(df1, df2, by = "id")
```