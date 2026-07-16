# CarSharing-Report-with-SQL-Queries-for-easy-access-and-collaboration
SIWES Technical Report: 
Relational Database Design and Demand Analysis for Car-Sharing Platform

**Author:** Cherish Onamila Akinmolayan
---

## 1. Introduction & Project Scope
Being tasked with working on a real-world transactional dataset tracking customer car rentals from January 2017 through August 2018. 

The primary objective of this project was to:
1. Standardize and clean the raw, unnormalized dataset (`CarSharing_df`) using spreadsheet formulas.
2. Normalize the data into a relational schema containing lookup dimension tables to eliminate redundancies and optimize data integrity.
3. Import the normalized tables into an SQL database environment.
4. Execute analytical queries to solve critical business problems sent in by the Operations Director (Linda), helping the team understand hourly, monthly, and seasonal demand factors.

---

## 2. Spreadsheet-Based ETL & Data Preprocessing (Part 1)
Before writing any SQL scripts, I used Google Sheets to clean and structure the raw records. Below are the formulas and the rationale behind the preprocessing steps:

 A. Missing Value Imputation:
 
To prevent gaps in the climate data, missing values in the continuous temperature variables (`temp` and `temp_feel`) were dynamically replaced with their corresponding column-wide averages using an `IF` logical condition:

=IF(ISBLANK(G3), ROUND(AVERAGE(G$3:G$8710), 2), G3)

B. Segmenting Temperature Ranges:

The continuous variable temp_feel was categorized into three discrete comfort bands ("Cold", "Mild", "Hot") to make the data more readable for seasonal forecasting. This was done using a nested `IF` structure:

=IF(H3 < 10, "Cold", IF(H3 <= 25, "Mild", "Hot"))

C. Unique Primary Key Generation:

To link our temperature tables cleanly, I built a composite key column (`temp_code`) that combines the raw metrics and the newly created categories:

=CONCATENATE(G3, "-", H3, "-", I3)

D. Weather Categorization:

Categorical weather conditions were encoded into numerical IDs to optimize storage performance:

=IF(J3="Clear or partly cloudy", 1, IF(J3="Mist", 2, IF(J3="Light snow or rain", 3, 4)))

E. Extracting Chronological Elements:

To track trends over time, I pulled localized hours, weekdays, and month names from the original timestamp strings:

=TEXT(B3, "hh")           -- Extracted Hour

=TEXT(B3, "dddd")         -- Extracted Weekday Name

=TEXT(B3, "mmmm")         -- Extracted Month Name



### 3. Database Normalization & Modeling (Part 2)
Following database normalization principles, I split the single master sheet into four distinct normalized sheets: CarSharing_df (core transactions), weather, temperature, and time. These were exported as separate CSV files.

Entity-Relationship Diagram (ERD)

The relationships below show how the three lookup dimension tables tie back directly to the central transactional table.

<img width="721" height="351" alt="CHERISH_SIWES_ER_DIAGRAM" src="https://github.com/user-attachments/assets/1329ae58-2eda-43ed-9ed0-94b00c4f38c9" />


SQL Schema Definition (DDL)

Below is the SQL code I ran to build the database container, define the data structures, and establish foreign key constraints:

SQL
-- Create Weather Dimension Table

CREATE TABLE weather (

    weather_code INT PRIMARY KEY,
    
    weather TEXT NOT NULL
);

-- Create Temperature Dimension Table

CREATE TABLE temperature (

    temp_code VARCHAR(25) PRIMARY KEY,
    
    temp DOUBLE,
    
    temp_feel DOUBLE,
    
    temp_category TEXT
);

-- Create Time Dimension Table

CREATE TABLE time (
    id INT PRIMARY KEY,
    
    timestamp TEXT,
    
    season TEXT,
    
    hour INT,
    
    weekday_name TEXT,
    
    monthday_name TEXT
);

-- Create Main Transaction Table (Fact Table) with Foreign Key references

CREATE TABLE CarSharing_df (

    id INT PRIMARY KEY,
    
    holiday TEXT,
    
    workingday TEXT,
    
    humidity INT,
    
    windspeed INT,
    
    demand DOUBLE,
    
    temp_code VARCHAR(25),
    
    weather_code INT,
    
    FOREIGN KEY (id) REFERENCES time(id),
    
    FOREIGN KEY (temp_code) REFERENCES temperature(temp_code),
    
    FOREIGN KEY (weather_code) REFERENCES weather(weather_code)
);

### 4. Analytical Query Performance & Business Insights (Part 3)
   
Using the newly structured relational database, I wrote and executed SQL queries to answer the performance questions outlined in Linda's email.

#### Question (a): Pinpointing 2017's Absolute Peak Demand
Goal: Locate the exact date and hour in 2017 when customer car rental demand was at its absolute highest.

SQL
SELECT t.timestamp, c.demand

FROM CarSharing_df c

JOIN time t ON c.id = t.id

WHERE t.timestamp LIKE '2017%'

ORDER BY c.demand DESC

LIMIT 1;

#### Analysis: System performance hit its absolute peak on June 15, 2017, at 5:00 PM (17:00). This strongly aligns with evening commute patterns under prime summer conditions.

#### Question (b): Pinpointing Peak and Trough Demand Cycles
Goal: Group and average historical demand across weekdays, months, and seasons to locate our highest and lowest performing operational categories.

SQL
SELECT t.weekday_name, t.monthday_name, t.season, AVG(c.demand) AS avg_demand

FROM CarSharing_df c

JOIN time t ON c.id = t.id

WHERE t.timestamp LIKE '2017%'

GROUP BY t.weekday_name, t.monthday_name, t.season

ORDER BY avg_demand DESC;

#### Analysis:
* System Peak: Sundays in July during Fall operations averaged the highest customer activity (Average Demand: ~5.0).
*  System Trough: Mondays in January during Spring operations showed the lowest overall engagement (Average Demand: ~3.1).

#### Question (c): Hourly Demand Analysis for Peak Weekdays (Sundays)
Goal: Run an hourly breakdown of average demand specifically on Sundays in 2017 to optimize vehicle availability.

SQL
SELECT t.hour, AVG(c.demand) AS avg_demand

FROM CarSharing_df c

JOIN time t ON c.id = t.id

WHERE t.timestamp LIKE '2017%' AND t.weekday_name = 'Sunday'

GROUP BY t.hour

ORDER BY avg_demand DESC;

#### Analysis: On Sundays, customer rental habits follow a clear curve that peaks around 3:00 PM (15:00) with a scale value of ~5.54. To capture this demand, maintenance and fleet logistics should be completed by 2:00 PM.

#### Question (d): 2017 Baseline Climate & Weather Profile
To understand how weather affects our operations, I ran a series of descriptive queries looking at temp distributions, general weather occurrences, and demand dynamics across temperature zones:

SQL
### -- 1. How often did we experience Cold, Mild, or Hot weather?
SELECT temp_category, COUNT(*) AS occurrences

FROM temperature

GROUP BY temp_category;

### -- 2. Which weather condition was the most prevalent?
SELECT w.weather, COUNT(*) AS volume

FROM CarSharing_df c

JOIN weather w ON c.weather_code = w.weather_code

GROUP BY w.weather

ORDER BY volume DESC;

### -- 3. What was the average demand relative to the temperature categories?
SELECT temp.temp_category, AVG(c.demand) AS avg_demand

FROM CarSharing_df c
\
JOIN temperature temp ON c.temp_code = temp.temp_code

GROUP BY temp.temp_category

ORDER BY avg_demand DESC;

#### Analysis:
The operating area is generally warm, with Hot weather occurring most frequently (196 instances), followed by Mild (134), and Cold (68).
Clear/Partly Cloudy conditions are by far the most prevalent, appearing 5,858 times.
Customers prefer renting cars when it is warm. Hot weather generated the highest average demand (~4.97), while Cold weather yielded the lowest (~3.38).

#### Question (e): Deep-Dive Control Analysis: July 2017 (Peak Month)
Goal: Analyze weather patterns specifically in July 2017 to isolate why this month recorded the highest average demand of the year.

SQL
SELECT w.weather, AVG(c.demand) AS avg_demand, COUNT(*) AS occurrences

FROM CarSharing_df c

JOIN time t ON c.id = t.id

JOIN weather w ON c.weather_code = w.weather_code

WHERE t.timestamp LIKE '2017%' AND t.monthday_name = 'July'

GROUP BY w.

ORDER BY avg_demand DESC;

#### Analysis: In July 2017, Clear or Partly Cloudy weather dominated (386 out of 456 operational hours), maintaining a high average demand of ~4.81. The complete absence of heavy rain or winter storms allowed the fleet to operate at maximum efficiency.

### 5. Appendices: Wind & Humidity Monthly Metrics
Because the wind and humidity data tables span across multiple months and are too large to fit in a single snapshot, the full query outputs have been broken down and documented chronologically below.

## Monthly Wind Speed Query
SQL
SELECT t.monthday_name AS month, AVG(c.windspeed) AS avg_wind, MAX(c.windspeed) AS max_wind, MIN(c.windspeed) AS min_wind

FROM CarSharing_df c

JOIN time t ON c.id = t.id

WHERE t.timestamp LIKE '2017

GROUP BY t.monthday_name;

*Wind Speed Output Screenshots*

Part 1 (Jan - Apr):

<img width="696" height="245" alt="Screenshot 2026-07-11 162019" src="https://github.com/user-attachments/assets/36cffdcc-39ef-47de-ba73-f318b7c9cfc3" />

Part 2 (May - Aug):

<img width="633" height="249" alt="Screenshot 2026-07-11 162057" src="https://github.com/user-attachments/assets/83f7fce9-5a55-4e90-aaf5-25ef22617ca6" />

Part 3 (Sep - Dec): 

<img width="670" height="106" alt="Screenshot 2026-07-11 162110" src="https://github.com/user-attachments/assets/dd4c3b11-a2b6-471e-bfc3-4868a32eda4f" />

## Monthly Humidity Query
SQL
SELECT t.monthday_name AS month, AVG(c.humidity) AS avg_hum, MAX(c.humidity) AS max_hum, MIN(c.humidity) AS min_hum

FROM CarSharing_df c

JOIN time t ON c.id = t.id

WHERE t.timestamp LIKE '2017%'

GROUP BY t.monthday_name;

*Relative Humidity Output Screenshots*

Part 1 (Jan - Apr):

<img width="788" height="242" alt="Screenshot 2026-07-11 162902" src="https://github.com/user-attachments/assets/ad1eccd7-1822-433b-b331-e6b3e6f35fe7" />

Part 2 (May - Aug): 

<img width="790" height="251" alt="Screenshot 2026-07-11 162918" src="https://github.com/user-attachments/assets/633a654f-d0fc-4b47-85c0-a3524c19d13e" />

Part 3 (Sep - Dec): 
<img width="973" height="250" alt="Screenshot 2026-07-11 162927" src="https://github.com/user-attachments/assets/6387f442-68fb-409c-aeb0-9e0717c6ac96" />

📂 Project Deliverables & Shared Assets

To ensure easy access and collaboration for the marketing and operations teams, all processed dataset tables have been organized and uploaded to a public cloud directory.

## 📁 Google Drive Project Folder: 👉 (https://drive.google.com/drive/folders/1Dyzr2NyBdC4VXjm8MTo4ZQlGUnQ35KI_?usp=drive_link)
Inside this folder, you will find:

Cherish_SIWES_Project.xlsx (The master spreadsheet containing your cleaned data and formula columns)

CarSharing_df.csv (The normalized transaction table)

time.csv (The time-dimension lookup table)

temperature.csv (The temperature-dimension lookup table)

weather.csv (The weather-dimension lookup table)
