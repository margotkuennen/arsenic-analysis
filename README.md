# arsenic-analysis
Analysis of the “Map of Arsenic concentrations in groundwater of the United States,” found on Data.gov catalog, with a focus on concentration trends in comparison to location or region.

### ENGR 315 Project - Arsenic Analysis

**Team Name:** The Aquifiers
**Names of Contributors:** Margot Kuennen, Jessica Neal, Helen Gikakis

### Objective and Motivation: 
The “Map of Arsenic concentrations in groundwater of the United States,” found on Data.gov catalog, provides groundwater arsenic concentration samples from several wells and springs in 49 U.S. states. The digital excel version of this dataset includes arsenic concentration, state and county identification, latitude and longitude, date, well depth, and other relevant data. This information was collected by the United States Geological Survey (USGS) and will allow us to observe regional patterns and variations. We will also compare concentrations to the Environmental Protection Agency’s (EPA) drinking water standard of 10 micrograms per liter. From this, we can form conclusions and determine which locations warrant further investigation. 

### Research Questions:
1.  **How do arsenic concentrations in groundwater differ in urban and rural regions, and how do these patterns relate to population data?**
    **Expected Answer:** numerical comparison of mean arsenic concentrations in rural versus urban areas, with a geographic distribution map for reference.  

    **Potential Benefits:** Observing differences in arsenic concentrations in both urban and rural areas will allow us to identify regions that require further testing. Analyzing the data will also help us recognize relationships between population density and higher arsenic concentrations. This will allow us to determine which communities have groundwater that is more vulnerable to contamination.  

2. **How do arsenic concentrations in groundwater in different states compare to the EPA’s drinking water standard?**
    **Expected Answer:** state comparison of arsenic concentrations and the percentage of samples that exceeds the EPA standard, with a bar graph visually demonstrating this.  

    **Potential Benefits:** When comparing arsenic concentrations across states, we can identify areas with a greater amount of groundwater samples exceeding the EPA drinking water standard. This will allow us to determine which states need additional monitoring.


3. **Is there a geographic connection between well-depth and arsenic concentrations?**
    **Expected Answer:** analysis of the relationship between well-depth and arsenic concentration using linear regression and an associated scatterplot.  

    **Potential Benefits:** Observing well depth and arsenic concentration will be useful when determining if having a deeper or shallower well affects the concentration level. This will allow us to identify patterns which could result in a solution that limits the number of locations that exceeds the EPA standards.  

## Introduction/Context of project: 
The goal of this project is to analyze the concentration of arsenic in groundwater in various regions across the US. In terms of context, arsenic is a highly toxic element that can disrupt cellular processes in humans. Contact with this substance can lead to many ill health effects including skin rashes and cancer. It is important to mention that the groundwater being analyzed in this project may not be the water source used by people living in that area. For example, a county with high levels of arsenic in the groundwater may be using a different water source rather than said groundwater. As of 2022, the world health organization establishes a provisional guideline of 0.01 mg/L for arsenic in groundwater, with the EPA having a standard of 10 micrograms per liter.  

## Implementation Details: 

### Question 1:

Before analyzing arsenic concentrations, groundwater samples must be classified as either urban or rural. Using the U.S. Census Bureau's 2000 urban-area boundaries, the sample locations will be sorted based on their geographic position. It is important to note that this classification has limitations, as the dataset was collected over several decades until 2001. To accomplish this, we will use the GeoPandas tool to conduct a spatial analysis of the samples and respective boundaries 

With the data samples sorted, we will then calculate metrics including mean, standard deviation, and number of samples using Pandas and NumPy. To further analyze these values, we plan to use a two-sided T-test to determine whether there is a significant difference in mean arsenic concentrations in urban versus rural areas. The t-stat and p-value will be used to determine whether to reject the null hypothesis. To make this comparison clear, a data map will be generated using Matplotlib, displaying rural and urban sample locations across the U.S. 

### Question 2:

To eventually compare state levels of arsenic concentrations in groundwater to the EPA drinking standard, the first step is to classify samples as above or below the maximum contaminant level of 10 micrograms per liter. A variable will be used to categorize the data samples as greater than or less than this value. Then, metrics will be calculated using Pandas and NumPy, including number of samples that exceed the maximum concentration, percent of samples that exceed the concentration, mean arsenic concentration, and total number of samples for each state.  

With the percent of samples that exceed the maximum contaminant level for each state, a bar chart will be generated using Matplotlib, showing the stated with the highest percentages for a visual comparison. In addition, a chi-square test will be utilized to determine if there is an association between states and their trend of arsenic levels exceeding the EPA standard.  

### Question 3:

To determine the patterns between well depth and arsenic concentrations, we will begin by organizing the data using Padas and NumPy.  The WELLDEPH column, and the AS_CONC column will be utilized. Samples with incomplete values will be excluded from the analysis and values reported below the detection limit will be considered separately.  

Using Python, we will perform linear regression. This will allow us to observe whether the arsenic concentrations increase or decrease when well depth increases.  We will generate a scatterplot which will allow us to visualize the trends. We will also separate the data into East and West regions and compare the regression results for each one.


## Results: 

### Question 1: How do arsenic concentrations in groundwater differ in urban and rural regions, and how do these patterns relate to population density?
With the data samples sorted, we calculated metrics including mean, standard deviation, and number of samples using Pandas and NumPy. A two-sided T-test was used to determine whether there is a significant difference in mean arsenic concentrations in urban versus rural areas. Additionally, a plot was created for visual comparison.

 ### Overall Results

### Arsenic Concentration Statistics by Region

| Region | Sample Count | Mean (µg/L) | Median (µg/L) | Std Dev (µg/L) |
|:---|---:|---:|---:|---:|
| Rural | 15,481 | 8.18 | 1.00 | 53.80 |
| Urban | 4,562 | 4.67 | 1.00 | 18.82 |

### Two-Sided T-Test

| Metric | Result |
|:---|---:|
| T-statistic | -6.8076 |
| P-value | 1.021 × 10⁻¹¹ |
| Significance Level (α) | 0.05 |
| Decision | Reject the Null Hypothesis |

### Urban and Rural Groundwater Sample Locations

![Figure 1. Map showing the locations of urban and rural groundwater arsenic samples.](graphical_results/arsenic_region_map.png)

**Figure 1.** Map showing the locations of urban and rural groundwater arsenic samples. Urban samples are shown in blue, and rural samples are shown in orange.

### Interpretation
In rejecting the null hypothesis, the urban versus rural sample classifications showed a statistically significant difference in mean arsenic concentrations, which is supported by the descriptive statics. The mean and standard deviation for Rural samples is noticeably higher, indicating that Rural areas have generally higher arsenic concentrations. 

### Data Limitations
It is important to consider several limitations within this analysis. The U.S. Census data was collected in the year 2000, while the arsenic concentrations in groundwater data was collected from 1970 - 2001. Additionally, the U.S. Census data only provided information defining urban regions, therefore areas outside of the urban boundaries were assumed to be rural. 




### Question 2: How do arsenic concentrations in groundwater in different states compare to the EPA's drinking water Standard?
We used python to analyze the USGS dataset. Using Pandas, we compared the concentrations in each state to the EPA drinking water standard of 10 micrograms per liter. Wecalculated the number of samples, the number and percent that exceeds the limit, and the abverage arsenic concentration per state.
 ### Overall Results

 - **Total Groundwater Samples:** 20,043
 - **Samples Above the EPA Standard:** 2,250
 - **Percenrage abive the EPA Standard:** 11.23%

 ### State Comparison
 Nevada had the highest percentage of samples above the limit at **41.71%**, followed by Arizona at **29.31%**, and North Dakota at **29.07%**.This shows that arsenic concentrations vary between states in the dataset.

 **Figure 2: Percentage of Groundwater Samples above the EPA Drinking water Standard by State**
![Arsenic Concentrations by State](graphical_results/arsenic_state_graph.png)

 ### Chi-Square Test
 A chi-square test was performed to determine whether there was an association between state and EPA exceedance status.

 - **Chi-Square Statistic:** 2203.84
 - **P-Value:** 0.00
 - **Degrees of Freedom:** 50
 - **Expected Counts Below 5:** 8

 We rejected the null hypothesis because the p-value was less than 0.05. The results suggest an association between state and arsenic exceedance status. 

 Eight expected counts were below five, so assumptions should be considered before making a final conclusion.

 ### Data Limitations
 The dataset has measurements that were below the laboratory detection limit. Saples with arsenic concentrations above the EPA standard had a "-" measurement remark.These results are understood as preliminary until the remarks are fully understood.

### Question 3: Is there a geographic connection between well-depth and arsenic concentrations?
A linear regression was performed,followed by a scatterplot. Data was separated into East and West regions to further compare the regression results for each one.
 ### Overall Results

![Figure 3. Linear regression scatterplot of well depth versus arsenic concentration.](graphical_results/arsenic_well_depth_scatter.png)
**Figure 3:** Linear regression scatterplot of well depth versus arsenic concentration.

 Full Dataset Linear Regression:
| Metric | Result |
|:---|---:|
| Slope | -0.001445 |
| Intercept | 7.8636 |
| Correlation Coefficient (r) | -0.011867 |
| R-squared | 0.000141 |

Regional Sample Counts

| Region | Sample Count |
|:---|---:|
| West | 8,218 |
| East | 7,647 |

West Region Linear Regression

| Metric | Result |
|:---|---:|
| Slope | -0.004389 |
| Intercept | 13.106 |
| R-squared | 0.000838 |

East Region Linear Regression

| Metric | Result |
|:---|---:|
| Slope | -0.000229 |
| Intercept | 2.9496 |
| R-squared | 0.000050 |


 ### Data Limitations
Overall 159 measurements were reported below the detection limits, and therefore these samples had a "-" measurement remark. This limitation would need to be studied further in future analysis.


## Conclusions:

### Question 1:
Based on the results from Question 1, it can be concluded that there is a significant difference between the arsenic concentration levels in urban areas and rural areas. With a mean concentration of 8.18 ug/L for rural areas and a mean concentration of 4.67 ug/L in urban areas, a trend emerged from the dataset. This supports the idea that rural areas in the United States generally have higher arsenic concentrations in groundwater, however, the generated plot also highlights the difference in number of samples for urban and rural areas. In terms of geography, this could be due to the natural occurrence of arsenic in some rocks and soil, which is likely less disturbed in rural areas. 

### Question 2: 
Our Python analysis shows that arsenic concentrations vary throughout each state, Nevada had the largest percent of samples that exceeded the EPA's drinking water standard at 48.71%, Arizona had 29.31%, and North Dakota had 29.07%. These results could relate to the geological mineral deposits and history of volcanic activity in Nevada. The P-value was nearly 0, suggesting that there is a statistical association between state and exceedance of the EPA standard. 

### Question 3:
This question was used to gather data such as, total groundwater samples which came to be 20043 with 15865 of those samples having complete well depth and concentration data. Samples reported below the detection limit were 6031 and 9834 for above or at the limit. Our findings indicate that groundwater exceedance percentages vary accross states, with many states being above or at the detection limit. It is interesting to observe the concentrations in comparison to their well-depth, although the results were difficult to form definite conclusions from. 

## Actions that need to be completed:

- Choose a relevant dataset that includes concentration, geographic location, identifications, and well-depth information. 
- Identify additional information or datasets needed for analytical comparison.
    - In this case, U.S. Census Data and EPA standards were chosen.
- With established questions, prepare dataset(s) by loading them in through a dataframe and excluding unnecessary descriptors.
- Perform a spatial join to classify groundwater samples as urban or rural based on their geographic locations.
- Calculate  statistics, including sample sizes, means, and standard deviations, to compare arsenic concentrations across urban and rural areas.
    - Perform statistical tests to find differences between urban and rural arsenic concentrations.
- Compare arsenic concentrations across states and evaluate the percentage of samples exceeding the EPA drinking water standard of 10 µg/L.
- Perform linear regression analyses to investigate the relationship between well depth and arsenic concentration.
- Generate visualizations, including maps, scatterplots, and other figures to display geographic patterns and results.
- Interpret the results in relation to the original research questions, considering potential environmental and geographic explanations.
- Document the findings, limitations, and conclusions in the project repository and presentation.


## Reflections
**Team Member 1:** Margot Kuennen 

In completing this dataset analysis assignment, it was beneficial to explore a topic that interests our team, connecting Python skills to real-world applications. It was ultimately surprising how much information we were able to extract and furthermore interpret from a relatively large dataset, providing useful results that would allow us to form conclusions. Approaching each question was not necessarily easy, but created a learning opportunity, especially in joining datasets and establishing coordinate systems, which seemed intimidating at the start of the project.  If our team were to do this again, I would suggest that we each have a role in all three questions, expanding our collective knowledge on each of the programming techniques that were used.  

Since the start of the semester, I have noticed growth in my programming skills, which were very limited before. I appreciated the opportunity to understand how the language works and why certain decisions are made. Additionally, I found that my time-management skills were improved due to the team assignments and project schedule requirements. In terms of lectures and assignments throughout the semester, I thought everything was relevant to the material and helpful to my understanding of Python and was overall manageable with other coursework. It would be even more helpful to incorporate assignments that allow students the freedom to choose their motivation and methods earlier in the semester.  

 

**Team Member 2:** Helen Gikakis 

In completing this project, I was exposed to working with data sets in a way that I had never before encountered. The process felt different than any coding assignment that I had come across in terms of data. I found the way that the data interacted with the code to be surprising. The process of this project helped us to learn more about the questions as the project progressed. The questions were based upon our data set at the time of these questions being developed. The data set had not been fully explored, so as the project progressed, the results gave further meaning to the questions asked. For example, east and west took on different meanings at the final stage of the project. If I were to repeat this project, I would look over the data more before coming up with a more specific question. The questions asked in this project tended to focus on the overall picture instead of getting into specifics. For example, finding two geography close counties with largely differing data would have been an interesting concept to form questions around.  

The pacing of this project kept deadlines clear and far in advance, for example the full code was due far before the actual presentation. Meaning that protracting was not really an option; this was quite different from engineering projects that I have had in the past. This project made it so the study habit of procrastination was not a good option. As for growth over the course, I think that this project specifically has made me more comfortable with working on large sets of data. This has also been my first time doing a coding group project where all the code involved was working on the same dataset and every person had a coding responsibility. This helped to facilitate growth in understanding how group work was done over a new medium.    

 

**Team Member 3:** Jessica Neal 

Throughout this assignment, I was able to use Python to analyze a dataset. I felt like I was furthering my growth as an engineer by strengthening my coding skills and applying them to a real-world situation that I was passionate about.  Specifically, when analyzing arsenic concentrations in groundwater, I was very surprised about how much these values varied between states. This assignment taught me about the importance of considering all aspects of the data including sample sizes, limitations, and statistical results. What surprised me the most was how I had to analyze this data to make comparisons fair across states. For example, some states had larger sample sizes which could result in higher numbers of exceedances than others. To troubleshoot this, I decided to compare each state by using their percentage of exceedance which eliminated the inconsistent sample sizes across each state. If I was to repeat this assignment, I would take more time observing the data and make a solidified plan for my code, rather than adjusting throughout the process.  

Since the start of this assignment, and the semester, I feel that I have grown significantly as a student pursuing an engineering degree. Coding and utilizing coding languages is vital as an engineer and lacking this knowledge was something that I initially was concerned about. However, now I feel that I am confident in my ability to use Python to analyze data and produce statistical results. I believe that I have improved my work habits by being able to break down larger problems into more manageable steps towards completion. However, I still feel that I could improve my time-management skills when working towards completing these goals while completing work for other classes. At the start of this assignment, I reviewed the notes and slideshows in lectures of the individual concepts; however, I faced difficulty when combining these concepts to a larger scale. I think with more practice or examples in class of how to combine these concepts would be helpful for future courses.


## References/Source Files:

[1] “Map of Arsenic Concentrations in Groundwater of the United States - ScienceBase-Catalog,” www.sciencebase.gov. https://www.sciencebase.gov/catalog/item/63140561d34e36012efa2b7f (accessed Oct. 30, 2026). 

[2] U. C. Bureau, “2000 Census Urban and Rural Classification,” Census.gov. https://www.census.gov/programs-surveys/geography/guidance/geo-areas/urban-rural/2000-urban-rural.html (accessed Oct. 30, 2026). 

[3] US EPA, “Drinking Water Arsenic Rule History,” US EPA, Oct. 13, 2015. https://www.epa.gov/dwreginfo/drinking-water-arsenic-rule-history (accessed Oct. 30, 2026). 

[4] World Health Organization, “Arsenic,” World Health Organization, Dec. 07, 2022. https://www.who.int/news-room/fact-sheets/detail/arsenic (accessed Oct. 30, 2026). 
