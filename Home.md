**What factors affect GDP**

**Abstract**

GDP is a very abstract concept for non-economics professionals. For people to have a bettering understanding of GDP, we used machine learning, data classification, data regression on our pre-processed datasets. From the results, we found out which regressors are mostly contributed to GDP. Then, we used many different kinds of visualization modules to present our results. Users can interact with each visualization modules. From these modules, users get a good view about GDP.

**Introduction(with motivation)**

 GDP(gross domestic product) is the mostly used measure of an economy’s output or production. The GDP impacts personal finance, investments and job growth. If you have a better understanding of GDP, you will know where to find the job, where to invest your money, etc. But GDP seems to be a very abstract concept for many non-economics professionals. When asked you about GDP, what is the first thing appears in your mind? How do you think CO2 emissions, technical articles are related to GDP? To answer these questions and to give people a clear view about GDP, we studied which kind of factors affect GDP. In the beginning, we listed as many factors as we can. Then, we removed the ones are not closed related to GDP, and there are 15 regressors left. In the following, we discussed the detail of our datasets. We used data classification and regression to process our datasets. Based on our results, we use a variety of visualization modules in our interface.

**Materials and Methods(dataset(s) and techniques)**

In terms of dataset, we download datasets from ‘World Bank Open Data’. Datasets choosed is listed as follows: 

1. GDP (constant 2010 US$)
2.  CO2 emissions (kg per 2010 US$ of GDP)
3. Commercial bank branches (per 100,000 adults)
4. Foreign direct investment, net inflows (BoP, current US$)
5. GINI index (World Bank estimate)
6. Government expenditure on education as % of GDP (%)
7. Internet users (per 100 people)
8. Labor force, total
9. Life expectancy at birth, total (years)
10. Mobile cellular subscriptions (per 100 people)
11. Railways, goods transported (million ton-km)
12. School life expectancy, primary to tertiary, both sexes (years)
13. Scientific and technical journal articles
14. Time required to start a business (days)
15. Unemployment, total (% of total labor force)

These datasets need to be preprocessed, because countries and years that missing data in every  dataset are different. What’s more, we want to use panel data in machine learning part, so we need to put every regressor with year and country in one table. 

Firstly, we choose year between 2004 to 2014 since data during this period are more completed. Secondly, we drop countries that missing data over three years. Thirdly, we fill the missing data with the average of column value. At this point, we get 15 table with data during 2004 to 2014. 

But countries in each table still not matched, it is hard to tell what countries should be chosen. So we do combination of countries in each tables. 

![image alt text](image_0.png) 

We get the best option, 10 regressors with 159 countries. Those regressors are listed as follows: 
1. CO2 emissions (kg per 2010 US$ of GDP)
2. Commercial bank branches (per 100,000 adults)
3. Foreign direct investment, net inflows (BoP, current US$)
4. Internet users (per 100 people)
5. Labor force, total
6. Life expectancy at birth, total (years)
7. Mobile cellular subscriptions (per 100 people)
8. Scientific and technical journal articles
9. Time required to start a business (days)

10. Unemployment, total (% of total labor force)

 

Finally, we have to combine 10 table together. Here is part of the final table. 

![image alt text](image_1.png)

* * *


For our pre-processed data, we presented the regressors on the world-map module. On this map, users can choose which regressor and which year to present. If the user hovers mouse on the country, the tooltip will be showing the related country name and regressor value. From this module, the user can have a clear view of how regressor distributed in different countries. 

![image alt text](image_2.png)

We separated the Foreign direct investment, net inflows (BoP, current US$) from previous regressors, because there are negative values in the foreign direct investment. The user can choose which year to present.  When user hovers mouse on each bar, it will show the exactly country name and foreign direct investment value.

![image alt text](image_3.png)




For CO2 emissions, we divided the world into six regions. We presented the total CO2 emissions on each region. The user can choose which year to present. When user hovers mouse on each region, the tooltip will appear to present the region’s name and the percentage of total CO2 emission.

![image alt text](image_4.png)

For classification part, we post an assumption, if GDP related directly with one or a group of attributes and how much they relate with the value of GDP. In order to prove the assumption, k-mean clustering algorithm is selected to train unlabeled datasets and try to find the relationships among 10 attributes. 

Phase one, taking the result of GDP as standard data, as shown in the following figure, we select GDP as the only attribute. The value of parameter k is a fixed number which equals to 3, as it could stand for the three degrees of countries development. 

![image alt text](image_5.png)

Phase two, groups with different combination of attributes are trained by k mean clustering algorithm, the results of which are compared respectively. By comparing those results, we could identify the best group with the highest similarity of result with that of GDP obtained in phase one.

We first train all 10 attributes together. The results, shown as the following figure, do not meet the fact. X axis stands for 3 clusters, undeveloped countries, developing countries, developed countries respectively  from left to right. Y axis stands for the number of instance for each cluster. 

![image alt text](image_6.png)

In order to reduce the effect of many irrelevant  attributes, the number of attributes of a group is reduced from 10 to 8, 6 and 4. However, what attributes would perform best  is a challenge to decide. Finally, the result with the attributes of labor force, CO2 Emission, Foreign Direct Investment, Life expectancy, performs the highest similarity with the result we obtained from phase 1.

![image alt text](image_7.png)

For regression part, we will use STATA14 as our statistical software. All regression will use GLS to predict. 

1. Linear Regression

We first assume these 10 facts have linear relationship with GDP and use both random effect and fixed effect. After that, we will do Durbin-Wu-Hausman test to judge which one is better. Then, we will estimate single linear regression for each fact just using the better effect. At the end, we will do linear regression with all 10 regressors. The linear regression can be like this:

					*GDP**it** *= α+β *X**it*

where X is a regressor. Because we have 10 regressors here, we might have 10 independent variables in our final model.

2. Non-linear Regression

For this part, we also estimated non-linear regression for these regressors separately, which is:

ln*GDP**it** *= α+β ln*X**it*

where X is a regressor.

At the end, we will combine all regressors together and get a final regression and test the highly correlation assumption.

## Tools

Raw data  visualization: D3.js, Jquery, D3plus.js, D3.json, 

Preprocessing: python scikit-learn library

Classification: WEKA

Regression: STATA14

Result visualization:  NVD3, D3.js

Website presentation: Nginx, Bootstrap

**Results and Uses Cases**

1. Linear Regression

    1. Durbin-Wu-Hausman test

We are under the null hypothesis: 

H0: no correlation between regressors and time effects.

vs. Ha: there is correlation between regressors and time effects

After test using STATA, we have 

![image alt text](image_8.png)

The P-value is 0 which is reject null hypothesis at 10% significance level. That means the random effect is not consistent, so we will use fixed effect as our final choice.

    2. Regression using fixed effect

We first test linear regression with fixed effect for each regressor separately. The result is shown in Table 1.

    3. Result analysis

In Table 1, each column represents a linear regression. The regression 1-10 shows a linear regression with a single regressor, each shows a relationship between GDP and a regressor. In regression 11, we do a linear regression for all regressors and using fixed-effect. We can see only 4 of them are significant, that means the other 6 regressors not correlate with GDP. The regression 12 shows the final result for fixed effect. We run an new linear regression just with 4 significant regressors. The coefficient of determination, also called R-square, is 98.68%. That shows how well the regression line approximates the real data points.

2. Non-Linear Regression

We take logistic function to each regressor and GDP. Then, we do exactly same thing with linear regression. For some value less than 0, we just drop these observations.

    4. Durbin-Wu-Hussman test

We are under the null hypothesis: 

H0: no correlation between regressors and time effects.

vs. Ha: there is correlation between regressors and time effects

After test using STATA, we have 

![image alt text](image_9.png)

The P-value is 0 which is reject null hypothesis at 10% significance level. That means the random effect is not consistent, so we will use fixed effect as our final choice.

    5. Regression with fixed effect

We first test linear regression with fixed effect for each regressor separately. The result is shown in Table 2.

    6. Result analysis

The non-linear regression is very similar with linear regression, each column represents a non-linear regression. The regression 1-10 shows a regression with a single regressor, each shows a relationship between GDP and a regressor. In regression 11, we do a non-linear regression for all regressors and using random-effect. We can see 9 of them are significant, only mobile cellular is not significant. The regression 12 shows the final result for fixed effect. We run an new non-linear regression with 9 significant regressors. The R-square is 96.74%.

3. Linear or Non-Linear

We just simply compare two R-square to judge which one is better. The linear regression model has higher R-square, so we will use linear regression as our final model.

Our final model is linear regression using fixed-effect:

![image alt text](image_10.png)

We can plug any 4 regressors in any years, the model will estimate a GDP for you.

![image alt text](image_11.png)

This scatter plot how good our model estimated. We have 390 observations as our test sets which is 25% of datasets. The blue points are real GDP and red points represent the GDP we estimated using above function. We can see all red points are close to its real data. That also shows the coefficient of determination is very high.

4. Visualization

For this part, we first standardize datasets because the unit is different and the difference is huge. After standardization, all data will at same mean (=0) and same standard deviation (=1)

5.1 In this chord chart, we want to show about how regressors relate with each other, plus GDP. For example, we could find out ‘Technology article’ contribute a lot to GDP. When the mouse is over different part, the chart would highlights the contribution.   

![image alt text](image_12.png)

5.2 From our data regression analysis, four regressors are proved to be mostly related to GDP, which are CO2 emissions, foreign investment, technical articles, labor force. From this pie-chart, we can find how each regressor contributes to GDP.  First, the user can decide how many regressors he/she wants to choose. Then, we do the linear-regression with all the selected regressors and GDP. The pie-chart shows the percentage of each regressors contribute to GDP. If the user hovers mouse on the pie, it will highlight that regressor and the percentage value.

![image alt text](image_13.png)

5.3 The following bundle chart shows the relation between 4 selected regressors, CO2 emission, labour force, Life expectancy, and Foreign direct investment net inflows, and other 6 unselected regressors. 

In order to clearly demonstration if one regressor would be affected by another, bundle chart is a good way to connect related two regressors with lines. For example, a regressor, labour force, is connected with internet users, mobile cellular subscriptions, and commercial bank branches by three lines. Therefore, we could conclude that the depend variable, labour force, is decided by these three independent variables to some extent. 

![image alt text](image_14.png)

**Conclusion**

In conclusion, CO2 emissions (kg per 2010 US$ of GDP), Foreign direct investment, net inflows (BoP, current US$), Labor force, total, Scientific and technical journal articles can affect GDP. By analyzing our final regression, it’s easy to see CO2 emissions has a negative effect on GDP. And its coefficient is higher than other regressors. CO2 emissions is a very important fact in our model. We can also find other three regressors all have positive effects on GDP. All three regressors make sense. But why CO2 emission has a negative effect on GDP? The "rich" countries may more focus on their air pollution problem, so they have less CO2 emissions.

GDP is the most important index to measure whether a country is "rich" or not. But some countries produce more goods and have more emissions. Air pollution problem is a main issue right now. It is possible for more GDP and less emissions from our final regression. It is possible that government take some policies to reduce emissions, reducing emissions not means reducing GDP. It must have a way to reduce emissions and not affect producing.



**Appendix**

Table 1

<table>
  <tr>
    <td>Regressor</td>
    <td>1</td>
    <td>2</td>
    <td>3</td>
    <td>4</td>
    <td>5</td>
  </tr>
  <tr>
    <td>CO2</td>
    <td>-2.19e+11
(2.79e+12)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Commercial bank branch</td>
    <td></td>
    <td>4.46e+10**
(1.35e+10)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Foreign investment</td>
    <td></td>
    <td></td>
    <td>28.3245**
(0.2853)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Internet user</td>
    <td></td>
    <td></td>
    <td></td>
    <td>6.13e+10**
(8.04e+9)</td>
    <td></td>
  </tr>
  <tr>
    <td>Labor force</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>13955.33**
(336.2062)</td>
  </tr>
  <tr>
    <td>constant</td>
    <td>2.79e+12**
(3.29e+11)</td>
    <td>1.98e+12**
(3e+11)</td>
    <td>3.69e+11**
(8.26e+10)</td>
    <td>8.47e+11**
(3.2e+11)</td>
    <td>6.95e+11**
(1.55e+11)</td>
  </tr>
  <tr>
    <td>Summary Statistics</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Test for all ui</td>
    <td>0.1</td>
    <td>0.09</td>
    <td>6.15</td>
    <td>0.17</td>
    <td>0.1</td>
  </tr>
  <tr>
    <td>R-square (overall)</td>
    <td>0.0001</td>
    <td>0.007</td>
    <td>0.8641</td>
    <td>0.0361</td>
    <td>0.5264</td>
  </tr>
  <tr>
    <td>N</td>
    <td>1562</td>
    <td>1562</td>
    <td>1562</td>
    <td>1562</td>
    <td>1562</td>
  </tr>
</table>


<table>
  <tr>
    <td>Regressor</td>
    <td>6</td>
    <td>7</td>
    <td>8</td>
    <td>9</td>
    <td>10</td>
  </tr>
  <tr>
    <td>Life expectancy</td>
    <td>1.8e+11**
(2.29e+10)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Mobile cellular</td>
    <td></td>
    <td>1.73e+10**
(5.94e+9)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Technical
articles</td>
    <td></td>
    <td></td>
    <td>3.51e+7**
(107063.7)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Time required</td>
    <td></td>
    <td></td>
    <td></td>
    <td>-7.37e+9
(3.83e+9)</td>
    <td></td>
  </tr>
  <tr>
    <td>Unemployment rate</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>-1.22e+11
(4.29e+10)</td>
  </tr>
  <tr>
    <td>constant</td>
    <td>-9.81e+12**
(1.6e+12)</td>
    <td>1.38e+12**
(4.97e+11)</td>
    <td>1.11e+11**
(2.68e+10)</td>
    <td>2.96e+12**
(2.58e+11)</td>
    <td>3.66e+12**
(4.05e+11)</td>
  </tr>
  <tr>
    <td>Summary Statistics</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Test for all ui</td>
    <td>0</td>
    <td>0.06</td>
    <td>0.9858</td>
    <td>0.06</td>
    <td>0.11</td>
  </tr>
  <tr>
    <td>R-square (overall)</td>
    <td>0.0386</td>
    <td>0.0054</td>
    <td>9.3</td>
    <td>0.0024</td>
    <td>0.0052</td>
  </tr>
  <tr>
    <td>N</td>
    <td>1562</td>
    <td>1562</td>
    <td>1562</td>
    <td>1562</td>
    <td>1562</td>
  </tr>
</table>


<table>
  <tr>
    <td>regressor</td>
    <td>11</td>
    <td>12</td>
  </tr>
  <tr>
    <td>CO2</td>
    <td>-1.82e+11**
(6.08e+10)</td>
    <td>-1.8e+11**
(5.79e+10)</td>
  </tr>
  <tr>
    <td>Commercial bank branch</td>
    <td>-9.92e+7
(2.1e+9)</td>
    <td></td>
  </tr>
  <tr>
    <td>Foreign investment</td>
    <td>2.379906**
(0.2372237)</td>
    <td>2.386636**
(0.2353181)</td>
  </tr>
  <tr>
    <td>Internet user</td>
    <td>-3.68e+8
(1.81+9)</td>
    <td></td>
  </tr>
  <tr>
    <td>Labor force</td>
    <td>247.9013**
(88.8373)</td>
    <td>238.127**
(84.36844)</td>
  </tr>
  <tr>
    <td>Life expectancy</td>
    <td>4.77e+9
(4.95e+9)</td>
    <td></td>
  </tr>
  <tr>
    <td>Mobile cellular</td>
    <td>7.14e+7
(1.13e+9)</td>
    <td></td>
  </tr>
  <tr>
    <td>Technical
articles</td>
    <td>3.21e+7**
(306882.8)</td>
    <td>3.22e+7**
(300933)</td>
  </tr>
  <tr>
    <td>Time required</td>
    <td>2.83e+8
(4.55e+8)</td>
    <td></td>
  </tr>
  <tr>
    <td>Unemployment rate</td>
    <td>-7.78e+8
(3e+11)</td>
    <td></td>
  </tr>
  <tr>
    <td>constant</td>
    <td>-1.4e+11**
(3e+11)</td>
    <td>1.85e+11**
(3.89e+10)</td>
  </tr>
  <tr>
    <td>Summary Statistics</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Test for all ui</td>
    <td>5.15</td>
    <td>8.46</td>
  </tr>
  <tr>
    <td>R-square (overall)</td>
    <td>0.9868</td>
    <td>0.9868</td>
  </tr>
  <tr>
    <td>N</td>
    <td>1562</td>
    <td>1562</td>
  </tr>
</table>


Table 2

<table>
  <tr>
    <td>Regressor</td>
    <td>1</td>
    <td>2</td>
    <td>3</td>
    <td>4</td>
    <td>5</td>
  </tr>
  <tr>
    <td>ln(CO2)</td>
    <td>0.5169513**
(0.0950409)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>ln(Commercial bank branch)</td>
    <td></td>
    <td>0.985912**
(0.0559859)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>ln(Foreign investment)</td>
    <td></td>
    <td></td>
    <td>0.8563**
(0.0093856)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Internet user</td>
    <td></td>
    <td></td>
    <td></td>
    <td>1.047902**
(0.0457077)</td>
    <td></td>
  </tr>
  <tr>
    <td>ln(Labor force)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>1.01155**
(0.0158985)</td>
  </tr>
  <tr>
    <td>constant</td>
    <td>25.97755**
(0.112426)</td>
    <td>23.29471**
(0.1398321)</td>
    <td>6.265356**
(0.2070708)</td>
    <td>22.64257**
(0.1379024)</td>
    <td>9.117502**
(0.2599198)</td>
  </tr>
  <tr>
    <td>Summary Statstics</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Test for all ui</td>
    <td>0.38</td>
    <td>0.02</td>
    <td>6.18</td>
    <td>4.25</td>
    <td>0.24</td>
  </tr>
  <tr>
    <td>R-square (overall)</td>
    <td>0.0187</td>
    <td>0.1667</td>
    <td>0.8563</td>
    <td>0.2532</td>
    <td>0.7231</td>
  </tr>
  <tr>
    <td>N</td>
    <td>1562</td>
    <td>1562</td>
    <td>1491</td>
    <td>1562</td>
    <td>1562</td>
  </tr>
</table>


<table>
  <tr>
    <td>Regressor</td>
    <td>6</td>
    <td>7</td>
    <td>8</td>
    <td>9</td>
    <td>10</td>
  </tr>
  <tr>
    <td>ln(Life expectancy)</td>
    <td>9.265695**
(-13.67556)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>ln(Mobile cellular)</td>
    <td></td>
    <td>1.38015**
(0.0810808)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>ln(Technical
articles)</td>
    <td></td>
    <td></td>
    <td>0.7563296**
(0.0065903)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>ln(Time required)</td>
    <td></td>
    <td></td>
    <td></td>
    <td>-0.3591987**
(0.0762618)</td>
    <td></td>
  </tr>
  <tr>
    <td>ln(Unemployment rate)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>-0.0485012
(0.1134976)</td>
  </tr>
  <tr>
    <td>constant</td>
    <td>-13.67556**
(1.829384)</td>
    <td>19.9278**
(0.3330045)</td>
    <td>20.03068**
(0.0526079)</td>
    <td>26.62829**
(0.2507264)</td>
    <td>25.58502**
(0.227429)</td>
  </tr>
  <tr>
    <td>Summary Statstics</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Test for all ui</td>
    <td>0.12</td>
    <td>6.86</td>
    <td>1.59</td>
    <td>0.01</td>
    <td>0.3</td>
  </tr>
  <tr>
    <td>R-square (overall)</td>
    <td>0.2284</td>
    <td>0.1575</td>
    <td>0.8947</td>
    <td>00.0141</td>
    <td>0.0001</td>
  </tr>
  <tr>
    <td>N</td>
    <td>1562</td>
    <td>1562</td>
    <td>1562</td>
    <td>1562</td>
    <td>1562</td>
  </tr>
</table>


<table>
  <tr>
    <td>regressor</td>
    <td>11</td>
    <td>12</td>
  </tr>
  <tr>
    <td>ln(CO2)</td>
    <td>-0.2250413**
(0.0194902)</td>
    <td>-0.2118076**
(0..0192005)</td>
  </tr>
  <tr>
    <td>ln(Commercial bank branch)</td>
    <td>0.0567317
(0.022256)</td>
    <td></td>
  </tr>
  <tr>
    <td>ln(Foreign investment)</td>
    <td>0.1744121**
(0.011479)</td>
    <td>0.0179543**
(0.0111613)</td>
  </tr>
  <tr>
    <td>Internet user</td>
    <td>0.3341034**
(0.0280057)</td>
    <td>0.3825691**
(0.0247612)</td>
  </tr>
  <tr>
    <td>ln(Labor force)</td>
    <td>0.5951317**
(0.017194)</td>
    <td>0.5814508**
(0.016872)</td>
  </tr>
  <tr>
    <td>ln(Life expectancy)</td>
    <td>0.969298**
(0.189535)</td>
    <td>1.16852**
(0.1749766)</td>
  </tr>
  <tr>
    <td>ln(Mobile cellular)</td>
    <td>0.0776411
(0.0306905)</td>
    <td></td>
  </tr>
  <tr>
    <td>ln(Technical
articles)</td>
    <td>0.2237432**
(0.0124951)</td>
    <td>0.2287177**
(0.0123794)</td>
  </tr>
  <tr>
    <td>ln(Time required)</td>
    <td>0.0895342**
(0.0172224)</td>
    <td>0.0957532**
(0.0172144)</td>
  </tr>
  <tr>
    <td>ln(Unemployment rate)</td>
    <td>0.0641491**
(0.0227065)</td>
    <td>0.07604046**
(0.0223405)</td>
  </tr>
  <tr>
    <td>constant</td>
    <td>4.352868**
(0.7952384)</td>
    <td>3.864036**
(0.0223405)</td>
  </tr>
  <tr>
    <td>Summary Statistics</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Test for all ui</td>
    <td>15.66</td>
    <td>18.33</td>
  </tr>
  <tr>
    <td>R-square (overall)</td>
    <td>0.9677</td>
    <td>0.9674</td>
  </tr>
  <tr>
    <td>N</td>
    <td>1491</td>
    <td>1491</td>
  </tr>
</table>



