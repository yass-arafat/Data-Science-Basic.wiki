### Classifying Data
We can classify data in two type
- **Types of data**
- **Measurement Levels**

![Data Classification](https://github.com/yass-arafat/Data-Science-Basic/blob/master/images/Classification%20of%20Data.png)

## Types of Data
- **Categorical data**
- **Numerical data**

### Categorical Data
- it should be category of data e.g -> Car category could be like BMW, Audi, Toyota etc.
- Another important thing is **YES NO QUESTIONS**. If we can ask y/n questions we can categorize those data like:
 do you love comedy shows? if yes then these people in comedy movie lover category etc. 

### Numerical Data
- **Discrete data** : No. of children, No of money do you have, what's your IELTS score etc.
- **Continuous data**: It's a bit complex. Your **weight** can be a continuous data if you think deeply. The machine you are measuring might show your weight discretely(like 55kg) but think!! if you loose some fraction of your weight the numbers could be infinite(hard to determine). it could be 49.123452132.... kg which is a continuous data. some more examples could be **HEIGHT, AREA, DISTANCE...**

## Measurement Levels
- **Qualitative**
- **Quantitative**
### Qualitative:
**1.** **Nominal**: 
- Nominal data be like categorical e.g -> four seasons: spring, autumn, winter, summer.
- Nominal scales are used for labeling variables, without any quantitative value.  “Nominal” scales could simply be called “labels.”
- nominal data can not be **ORDERED**.

![nominal cales](https://github.com/yass-arafat/Data-Science-Basic/blob/master/images/nominal-scales.png)

**2.** **Ordinal**:
- With ordinal scales, the order of the values is what’s important and significant, but the differences between each one is not really known.
- Ordinal scales are typically measures of non-numeric concepts like satisfaction, happiness, discomfort, etc.

![ordinal sclaes](https://github.com/yass-arafat/Data-Science-Basic/blob/master/images/ordinal-scales.png)

Take a look at the example above.  In each case, we know that a #4 is better than a #3 or #2, but we don’t know–and cannot quantify–how much better it is.  For example, is the difference between “OK” and “Unhappy” the same as the difference between “Very Happy” and “Happy?”  We can’t say.

### Quantitative:
**1.** **Interval**
- Interval scales are numeric scales in which we know both the order and the exact differences between the values.
- The classic example of an interval scale is Celsius temperature because the difference between each value is the same.  For example, the difference between 60 and 50 degrees is a measurable 10 degrees, as is the difference between 80 and 70 degrees.
- Interval scales are nice because the realm of statistical analysis on these data sets opens up.  For example, central tendency can be measured by mode, median, or mean; standard deviation can also be calculated.
- the problem with interval scales: they don’t have a “true zero.”

For example, there is no such thing as “no temperature,” at least not with celsius.  In the case of interval scales, zero doesn’t mean the absence of value, but is actually another number used on the scale, like 0 degrees celsius.  Negative numbers also have meaning.  **Without a true zero, it is impossible to compute ratios.**  With interval data, we can add and subtract, but cannot multiply or divide.

Confused?  Ok, consider this: 10 degrees C + 10 degrees C = 20 degrees C.  No problem there.  20 degrees C is not twice as hot as 10 degrees C, however, because there is no such thing as “no temperature” when it comes to the Celsius scale.  When converted to Fahrenheit, it’s clear: 10C=50F and 20C=68F, which is clearly not twice as hot.  I hope that makes sense. Bottom line, interval scales are great, but we cannot calculate ratios, which brings us to our last measurement scale…

**2.** **Ratio**
- Ratio scales are the ultimate nirvana(an ideal state) when it comes to data measurement scales because they tell us about the order, they tell us the exact value between units, AND they also have an absolute zero–which allows for a wide range of both descriptive and inferential statistics to be applied.
- if person 1 have 4 orange and person 2 has 8 orange we can say that person 2 can have 2 times orange more than person 1. we can calculate ratio(8/4 = 1 : 2) here.