Sleep and social anxiety
================

## Load package

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(janitor)
```

    ## 
    ## Attaching package: 'janitor'
    ## 
    ## The following objects are masked from 'package:stats':
    ## 
    ##     chisq.test, fisher.test

``` r
library(ggthemes)
```

## Load dataset

## Tidy column names

``` r
# Automatically converts "Old Column" to "old_column"
tidy_name_data <- clean_names(raw_data)
```

## Select columns

``` r
# Selects only the age and height columns
selected_data <- tidy_name_data %>% 
  select(sleep_hours, anxiety_level_1_10)
```

## Visualise data

``` r
# Creates an empty graph
ggplot(data = selected_data,
       mapping = aes(x = sleep_hours, y = anxiety_level_1_10))+
  geom_point(mapping = aes(color = sleep_hours)) +
  geom_smooth(method = "lm")+
  scale_x_continuous(breaks = 1:12, limits = c(0, 12), minor_breaks = NULL) +
  scale_y_continuous(breaks = 1:10, limits = c(0, 10), minor_breaks = NULL) +
  theme_minimal() +
  labs(
    title = "Social Anxiety and Sleep Hours",
    subtitle = "Relationship between social anxiety level and sleep hours",
    x = "Sleep Hours", y = "Social Anxiety Level (1-10)", color = "Sleep Hours")
```

    ## `geom_smooth()` using formula = 'y ~ x'

    ## Warning: Removed 1 row containing missing values or values outside the scale range
    ## (`geom_smooth()`).

![](sleep_and_social_anxiety_files/figure-gfm/visualisation-1.png)<!-- -->
