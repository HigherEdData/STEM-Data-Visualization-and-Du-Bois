---
title: "Reading STEM Charts"
teaching: 10
exercises: 10
---

:::: instructor

We find that this lesson site is pedagogically very effective when used as 
lecture notes and learning activity instructions. We do not recommend lecturing 
with a screen share of the lesson site or projection of the lesson site.
This combination of text, activity prompts, and verbal narration tends to exceed effective cognitive loads for learners.

But this lesson works best with slides that include 1) photos from the production of the Du Bois charts and the Paris World Expo, and 2) examples of Du Bois charts. We provide these images within the lesson site so that you can open them in separate browser tabs for display while you lecture. 

Alternatively, you can copy and modify [Google Slides deck](https://docs.google.com/presentation/d/1D9f5neRZ0fPNMgI4RHjipco_vGyvu26wZqU-LI34RgQ/) with all of the images for this episode.

Subsequent episodes will have links to separate Google Slide Decks with their 
images.

::::::::::::

<iframe width="560" height="315" src="https://www.youtube.com/embed/z77Icn64w5c?si=KzlYNPA-kaA8-qjO" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### This video lecture content is also available in:

* [Google Slides](https://docs.google.com/presentation/d/1D9f5neRZ0fPNMgI4RHjipco_vGyvu26wZqU-LI34RgQ/) that can be copied and edited. 

* A scrollable version below.

:::::::::::::::::::::::::::::::::::::: questions 

- What are the major STEM chart types that are used by Du Bois?
- What universal design practices can make charts more accessible and effective?
- How to interpret STEM charts?
- What types of charts are suitable for nominal, ordinal, or continuous variables?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives
- Understand which chart types are best suited for data with different levels of measurement (nominal, ordinal and continuous).
- Read and interpret the analysis in one of the Du Bois charts.
- Identify best practices for chart accessibility and impact in a Du Bois chart.
- Draw a STEM chart by hand using statistics that describe real data.


::::::::::::::::::::::::::::::::::::::::::::::::


## Data and Chart Types

- We use **different charts based on variable types** and the relationships between the variables.
- **Du Bois** used variants of commonly used graph types: (pie, bar, Cartesian line charts, and choropleth maps).

### Fan Chart and Bar Chart
<figure>
<div>
<img src="files/fanchart.jpg" width="40%"/>
<img src="files/barchart.jpg" width="40%"/>
</div>
</figure>

### Cartesian Line Chart and Choropleth Map
<figure>
<div>
<img src="files/linechart.jpg" width="40%"/>
<img src="files/statmap.jpg" width="40%"/>
</div>
</figure>



### More complex charts
- You can also explore more **complex applications** of these chart types using the [Du Bois Resources repository for this lesson:](https://github.com/HigherEdData/Du-Bois-STEM)
- These more complex chart applications include the **fanciful Du Bois spiral, stacked bar charts, and integrated photographs.**

<figure>
<div>
<img src="files/spiral.jpg" width="30%"/>
<img src="files/conjugal.jpg" width="30%"/>
<img src="files/expenditure.jpg" width="40%"/>
</div>
</figure>


### Data and Variable Types

Data is how we store and represent information. Data is usually in tabular form with rows and columns (think Excel spreadsheet). The rows are the observations, and the columns are the variables. A variable is the way we store information that changes, for example height or population size. 

We use different charts based on variable type. Variables have usually have the following key types and are sometimes referred to as levels of measurement:

- **Nominal variable** is a variable that has a categorical "value." Examples: demographic group or species.
- **Ordinal variable** is a variable that has ordered values, but the ordder does not have calculable values between the ordered values. For example, Likert scale (Strongly agree, agree, disagree, and strongly disagree) or spicy level (mild, medium, hot).
- **Numeric/Continuous variable** is a variable that has calculable and actual values. Examples: distance, duration, quantity. Sometimes these variables are referred to as continuous.

### Types of Statistics

Charts commonly use visual elements to represent statistics computed from either nominal, ordinal, or numeric/continuous variables, including:

- **Proportions** (from nominal or ordinal variables) For example, the proportion of people who are women or the proportion of people who either strongly disagree or disagree.
- **Frequencies** (from nominal, ordinal, or a quartile of numeric/continuous variables) For example, the number of people who put strongly agree or agree.
- **Central tendencies** like means, medians (from numeric/continuous variables) For example, the average height of a sample population.

### Number of variables

Different charts are also used to represent data for multiple related variables.

- **Univariate** is one variable. Typical charts used for nominal univariate graphs are pie charts.
- **Bivariate** are two variables. For example, a scatter plot with two numerical variables.

But even pie charts, which represent a distribution across categories of a single categorical variable, can be used to represent data for multiple variables by splitting the chart into separate panels for units in different subcategories.

## Chart Types

### Pie Charts

- **Pie charts** illustrate the
proportion (or percentage) of units observed in different exclusive categories (like occupations) within a population, with 
all the percentages adding up to 100%.
- This univariate approach analyzes a distribution across one nominal variable.
- **Du Bois' fanchart variant of a pie chart** below creatively compares 
distributions of people across one categorical variable (occupations)
within categories for another variable (race). This bivariate approach analyzes a nominal variable across another nominal variable.

![](files/fanchart.jpg){width=500px}



### Bar Charts

- Bar graphs compare statistics for one variable
across bar categories for another variable.
- As in the graph below, a bar graph can represent **statistics for a nominal or ordinal variable** like frequencies or percentages of literacy **within bar categories** of the other variable (in this case nation). This bar graph thus visualizes elements of a **contingency table.**
- A bar graph can also represent **statistics of numeric/continuous variables** like means **within bar categories** of another variable.
- **Cluster bar charts** can be used for comparisons across additional nominal variables.


![](files/barchart.jpg){width=500px}



### Cartesian Line Charts

- These graphs allow us to represent relationships between
two variables with numeric/continuous measures.
- The **Cartesian line graph** below represents the frequency of the total population within the white and Black categories of a race variable on the Y-axis over year as a numeric/continuous variable on the X-axis.
- **Line graphs** can also use multiple lines for different categories of a variable (like race) to represent the relationship of a 2nd numeric/continuous variable (like average income) on the Y-axis between those categories *and* across variation in a third continuous variable on the X-axis (like year).
- **Scatter plots** use a similar framework, plotting a point for each observed unit according to its numeric/continuous observed values for one variable on the Y-axis and another variable on the X-axis. Regression or fitted lines
then represent the relationship between these two variables.
- **Time series line graphs**, with
time on the x-axis, are the
most common type of Cartesian line
graph.

![](files/linechart.jpg){width=500px}



### Choropleth Maps

- **Choropleth maps** graph geo-spatial distributions of numeric/continuous interval-ratio
variables (like the Black
population of the U.S.) across categorical geographic units
like states.
- In our mapping activity, we review methods for choosing
choropleth (color and shading) categories that represent
different ranges of continuous measures (like Black population size)
between geographic units.

![](files/statmap.jpg){width=500px}


### Other chart variants
This diagram offers a tool for choosing between additional variants of (chart types for different types of data and analyses:)[https://github.com/HigherEdData/Du-Bois-STEM]

![](files/chart-types.png)



## Design Aesthetics and Accessibility

While Du Bois sought to make his visualizations accessible to broad
audiences, advances in universal design practices do even more to
make visualizations accessible to people with diverse visual,
cognitive, auditory, or motor strengths and needs. Practices include:

* Keeping visuals as simple as possible, presenting only
information necessary for analysis.

* Color-blind friendly use of color and contrast, avoiding
over-reliance on color

* Alternative text (alt text) that screen readers can use to provide
an audio description of images.

* Descriptive titles and labels
* Offering both visual and non-visual formats

* Including narrative text with context and summaries

## Context and Data Story

Du Bois presented his graph for illiteracy among Black Americans and other
nations (left), together with the graph of Black illiteracy in Georgia from 1865
to 1900. What data story do these 2 graphs tell together?

<figure>
<div>
<img src="files/barchart.jpg" width="40%"/>
<img src="files/ill2.jpg" width="40%"/>
</div>
</figure>

## Literacy Bar Chart: a worked example

![](files/barchart.jpg){width=500px}

::::::::::::::::::::::::::::::::::::: challenge 


### Challenge 1: Reading the Chart

* What type of chart is this?
* What variables are plotted on the chart? Are the variables nominal/categorical, ordinal, or numeric/continuous?
* What statistics (proportions, frequencies, mean, etc...) are plotted?
* Which category is highlighted?
* How does Black illiteracy
compare to literacy in other
countries on the chart?

::::::::::::::::::::::::::::::::::::: hint

How does Black illiteracy (the red bar) compare with other countries

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: solution

### Answers
 * What variables are plotted: Country, Illiteracy rate
 * Variable types: Country is categorical. Illiteracy rate is numeric/continuous, though it is derived from person-level categorical measures (literate or not literate)
 * Statistics plotted: Proportions (as percentages) of illiteracy rate
 * The Black illiteracy rate is highlighted.
 * Black illiteracy is in the middle of the range for European countries -- higher than for some and lower than for others.
 
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 

### Challenge 2: Assessing Design Aesthetics and Accessibility

What makes the bar chart above  easy or
difficult to understand?

How is the chart aesthetically
appealing? How could could it be
more appealing?

How does this chart take its
audience into consideration?

What tools would you need to create
this graph by hand?

::::::::::::::::::::::::::::::::::::: solution

### Answers

This visual, a conventional bar graph,
uses spot color to highlight the data
for Black Americans compared to
other countries, showing the
illiteracy rate to be at the midpoint
compared to other nations.

The chart portion is a large
percentage of the canvas, simply
showing the message.

Note the bilingual labels and titles (a
nod to the venue and audience).

::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::


:::::::::::::::::::::::::::::::::::: challenge

## Challenge 3: Re-Create with Modern Data and Accessible Design

Activity: Hand draw a recreation of
Du Bois’ graph using the data below
on college attainment today.

Building what accessible design
improvements can you make?


![mod-data-chart](files/hand-drawn-bar20.jpg)

Data: 

```
Country		College

Russia		60
Ireland		54
Sweden		49
France		42
Black U.S. 
Residents	36
Austria		36
Hungary		29
Serbia		28
Romania		20
Italy		20
```

::::::::::::::::::::::::::::::::::::: solution

![](files/mod-data-chart.png){width=500px}

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: keypoints 

- Even simple chart types can convey interesting meaning. Color can be used to emphasize points
- Use specific charts based on their variable type.
- Du Bois’ data charts show best practices for STEM chart accessibility and effectiveness. 
- Interpret charts by identifying the variables and statistics.

::::::::::::::::::::::::::::::::::::::::::::::::

[r-markdown]: https://rmarkdown.rstudio.com/
