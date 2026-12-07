Overview:

Company Layoffs 2020–2023: Largest Totals vs. Hardest Hits

**[Interactive dashboard on Tableau Public](https://public.tableau.com:9443/views/Tableu_Visualization_Layoffs/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

*[![Dashboard preview](dashboard_preview.png)](https://public.tableau.com:9443/views/Tableu_Visualization_Layoffs/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link) 
*SQL cleaning and analysis of 1,000 layoff events (Mar 2020 – Mar 2023), visualized in Tableau.*

Key findings
- Totals and severity tell different stories.** Post-IPO companies account for about half of all layoffs in this dataset (~96K of 193K people), yet cut only ~15% of their staff on average.
- Early-stage companies cut the most, proportionally.** Seed and Series A cut ~69% and ~40% of staff on average (28 and 66 companies). About 45% of Seed records are full shutdowns.
- Concentrated in time and place.** January 2023 was the worst month (~39.6K people), and the U.S. accounts for about two-thirds of all layoffs.

Dashboard
Map (where) · monthly trend with running total (when) · top companies, toggling between total and % laid off (who) · average % cut by funding stage (which stages). Clicking any chart filters the others, and there are date, country, and industry filters.

Method notes and limitations
- Percentages are averaged, never summed, since a sum of percentages is meaningless.
- Missing values (184 without a total, 212 without a percentage) are excluded from the calculations that need them, not treated as zero. The stage chart leaves out unknown stages, and tooltips show sample sizes.
- Data ends March 2023, so 2023 is a partial year.
- These results show which stages cut the largest share of staff, not why. The data has no company-size column, so I cannot tell whether stage or size is the driver.
- Findings describe patterns, not causes.

---

In the Exploratory Data Analysis project, I explore and build upon the data I cleaned in my [Cleaning Layoff Data](https://github.com/Dannys-Portfolio/Cleaning_Layoff_Data.git) project.

Using MySQL, I prepared the company layoffs dataset for analysis. I performed the following steps: 

- Removed duplicate records using ROW_NUMBER() and PARTITION BY
- Standardized company names using TRIM()
- Standardized industry names
- Standardized country names
- Converted date values into the DATE format
- Identified and handled NULL and blank values
- Used a self-join to populate missing industry values
- Removed records with insufficient data
- Removed the temporary row_num column

---

Then, I explored the dataset further:

- Identified the date range covered by the dataset
- Analyzed total layoffs by company, industry, country, year, and funding stage
- Examined companies where 100% of reported employees were laid off
- Calculated monthly layoffs
- Created a rolling total of layoffs over time
- Identified the top five companies by layoffs for each year using DENSE_RANK()
- Compared the number of companies and average percentage laid off across funding stages
- This project demonstrates the use of the following:
  - SELECT
  - WHERE
  - GROUP BY
  - ORDER BY
  - Aggregate functions, such as, SUM(), MAX(), MIN(), COUNT(), and AVG()
  - YEAR() and SUBSTRING() for date-based analysis
  - Common Table Expressions (WITH)
  - Window functions
  - SUM() OVER() for rolling totals
  - DENSE_RANK() with PARTITION BY for yearly rankings
  - Conditional filtering of NULL values

---  
  
Key Areas Explored:

- Layoffs Over Time:
  - I performed monthly and yearly aggregations to identify changes in the volume of reported layoffs over the period covered by the dataset.

- Companies:
  - I ranked companies based on their total reported layoffs. Additionally, a yearly ranking was also created to reveal the five companies with the highest reported layoffs for each year.

- Industries and Countries:
  - I aggregated by industry and country to identify where the largest numbers of reported layoffs occurred.

- Funding Stage:
  - I compared funding stage, number of companies, and average percentage laid off to find patterns in layoffs across different stages of company development.

---

Files:

1.) layoffs_raw_data.csv - Original layoffs dataset (uncleaned)

2.) layoffs_data_cleaning.sql - SQL script containing the complete data cleaning process

3.) layoffs_cleaned_data.csv - Final dataset (cleaned)

4.) Exploratory_Data_Analysis_Script.sql — SQL queries and explanations of their use cases for this exploratory data analysis

5.) dashboard_preview.png - Includes ink to interactive dashboard

