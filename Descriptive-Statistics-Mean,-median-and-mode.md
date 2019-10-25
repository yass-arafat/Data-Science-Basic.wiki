# Measures of Central Tendency

### Mean
- Simple average
- denoted by μ for population and x-bar for sample
- formula : 
```
Mean  = (x1 + x2 + x3 + .... + xn)/N
```
- Although Mean is the common measures but it has a huge downside. It's easily affected by OUTLIERS.
 
**Example :**

> In this below pictures, here are the prices of pizza and 11 different locations in New York City and 10 different locations in LA. If we calculate the **means of the two data sets** using the formula for the mean. In NYC we get 11 whereas for L.A. just 5.5 on average pizza in New York can be twice as expensive as in L.A. **The problem is that in our sample we have included one posh place in New York where they charge 6 for pizza.** And this **doubled the mean** what we should take away from this example is that the mean is not enough to make definite conclusions.

![](https://github.com/yass-arafat/Data-Science-Basic/blob/master/images/Mean-example.png)

### SO, how we can solve this problem?

### Median
- Through median we can solve this problem
- To calculate in median we have to order our data set first

```The median of the data set is the number at position (n + 1) / 2 in the ordered list```

So, if we take the median of NYC, it is at the sixth position or 6 dollars much closer to the observed prices than the mean of 11 dollars and for LA, the median is that position 5.5. In cases like this the median is the simple average of the numbers at positions 5 and 6. Therefore at the median of L.A. prices is $5.5. Here now, we have understood that
> **The median is not affected by extreme prices which is good when we have posh New York restaurants**

![](https://github.com/yass-arafat/Data-Science-Basic/blob/master/images/median.png)

### MODE
- Mode is the value that appears in the Data sets **OFTEN**.
> **Like if we calculate the frequency of NYC data sets, we see the price $3 has appeared 3 times. so the mode is 3 and for LA, there is no mode as all appears at once. By mean and median of NYC we got the idea that prices are high(11 and 6) although that's not 100% true which we understand from calculating the mode.**

### Which measures is best?

There is no best. But using only one is definitely the worst.