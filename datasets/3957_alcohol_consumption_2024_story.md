# Alcohol_Consumption_2024

- DASL page: https://dasl.datadescription.com/datafile/alcohol_consumption_2024/
- Download ID: 3957
- Methods: Data Display, Summaries
- Source: https://www.niaaa.nih.gov/sites/default/files/pcyr1970-2022.txt
- Number of cases: 118720
- Archived: 2026-12-05

## Story

These are the annual numbers of per capita wine consumption (in gallons) in America from 1970 to 2022.

This file contains data on apparent per capita alcohol consumption by State and
type of alcoholic beverage for the years from 1970 through 2022.
Note: This file includes updates to previous population estimates for years 2020-2021.
For an understanding of the methods used in calculating apparent per capita
alcohol consumption, see:

Nephew, T.M., Yi, H., Williams, G.D., Stinson, F.S., and Dufour, M.C., 2004.
U.S. Alcohol Epidemiologic Data Reference Manual, Vol. 1, 4th ed.
U.S. Apparent Consumption of Alcoholic Beverages Based on State Sales,
Taxation, or Receipt Data. Bethesda, MD: NIAAA. NIH Publication No. 04-5563.
(Available to download in PDF format at http://pubs.niaaa.nih.gov/publications/manual.htm)

and

Slater, M.E., and Alpert, H.R., 2024.
Surveillance Report #121: Apparent Per Capita Alcohol Consumption:
National, State, and Regional Trends, 1977-2022. Bethesda, MD: NIAAA.
(Available to download in PDF and HTM formats at http://pubs.niaaa.nih.gov/publications/surveillance.htm)

Data follow the record layout below:

Column(s) Variable
——– ——–
1-4 Year (4-digit calendar year)
6-7 Geographic ID code (FIPS code)
9 Type of beverage (see specification below)
11-20 Gallons of beverage
22-30 Gallons of ethanol (absolute alcohol)
32-40 Population (age 14 and older)
43-47 Gallons of ethanol per capita age 14 and older
**(divide per capita gallons by 10,000 to obtain correct value)**
49-50 Decile for per capita consumption age 14 and older
(1 if state is ranked in top 10% by per capita consumption,
2 if in 10%-20%, etc.)
52-60 Population (age 21 and older)
63-67 Gallons of ethanol per capita age 21 and older
**(divide per capita gallons by 10,000 to obtain correct value)**
69-70 Decile for per capita consumption age 21 and older
72 Type of data source
74-76 Time-varying alcohol by volume (ABV)
**(divide ABV by 1,000 to obtain correct value)**
78-86 Gallons of ethanol derived from time-varying ABV

Type of beverage:

1 Spirits
2 Wine
3 Beer
4 All beverages
