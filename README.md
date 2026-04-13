---
title: "Assignment 12"
author: "Johnny Nguyen"
date: "2026-04-13"
output: html_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```

## R Markdown Introduction

This is an R Markdown document. Markdown is a simple and useful formatting syntax for authoring HTML, PDF, and MS Word documents. In this document, you will see code that can be executed as well as typed out comments.

When you click the **Knit** button a document will be generated that includes both content as well as the output of any embedded R code chunks within the document. You can embed an R code chunk like this:

```{r cars}
library(ggplot2)
data(mtcars)
mtcars

```

## Including Plots

You can also embed plots, for example:

```{r pressure, echo=FALSE}
summary(mtcars$mpg)
ggplot(mtcars, aes(x=mpg)) + geom_histogram(binwidth=5)


```

## Narrative Paragraph
We will load the mtcars dataset in order to see how weight affects mileage and plot it with a graph
(example code)


Note that the `echo = FALSE` parameter was added to the code chunk to prevent printing of the R code that generated the plot.

```{Equation display}
Here is a displayed multiplication equation:

$$
6 \times 8 = 48
$$

And another one:

$$
7 \times 3 = 21
$$

```

