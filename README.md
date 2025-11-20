#                                                    **Chinook Music Sales Dashboard**



### &nbsp;                                                                  A Power BI Data Analytics Project



###### **Project Overview**



* This project presents a comprehensive analysis of the Chinook Music Store database using Power BI.
* The dashboard highlights key business metrics such as revenue performance, customer distribution, country-wise sales, genre preference, and monthly trends.
* The aim is to demonstrate effective data modeling, DAX measure creation, and professional dashboard design.



###### **Key Features**



* Total Revenue, Tracks Sold, and Customer Metrics
* Country-wise Revenue Breakdown
* Genre-wise Sales Distribution
* Monthly Revenue Trend Analysis
* Count of Countries Contributing to Revenue
* Fully interactive slicers and tooltips for enhanced user exploration



###### **Dataset Description**



The project uses the Chinook Database, which includes:



* Customers
* Invoices
* InvoiceLine
* Tracks
* Genres
* Artists
* Albums



All tables were imported and transformed in Power BI, followed by proper data modeling and DAX implementation.



###### **Data Modeling**



The following relationships were established for analytical accuracy:



`Invoice\[InvoiceDate]` → `Date\[Date]`

`Invoice\[InvoiceId]` → `InvoiceLine\[InvoiceId]`

`InvoiceLine\[TrackId]` → `Track\[TrackId]`

`Track\[GenreId]` → `Genre\[GenreId]`

`Invoice\[CustomerId]` → `Customer\[CustomerId]`



A dedicated Date Table was created with:



\* Year

\* Month

\* Month Name

\* Sort Order



This enabled correct chronological ordering and time-based calculations.



###### **Measures**



* Key DAX measures used:
* Total Revenue = SUM(InvoiceLine.Total)
* Total Tracks Sold = SUM(InvoiceLine.Quantity)
* Total Customers = DISTINCTCOUNT(Customer.CustomerId)
* Number of Countries = DISTINCTCOUNT(Customer.Country)



###### **Insights**



* &nbsp;The United States generated the highest revenue among all countries.
* &nbsp;The Rock genre contributed the most to overall sales.
* &nbsp;Monthly revenue showed fluctuations with clear peak periods.
* &nbsp;A total of 24 countries contributed to Chinook’s overall revenue.



These insights can support strategic decisions in marketing, genre promotion, and customer engagement.



###### **Tools Used**



* &nbsp;Power BI Desktop
* &nbsp;SQL for understanding database schema
* &nbsp;DAX for measures and calculated columns



###### **About the Chinook Database**



The Chinook dataset represents a digital music store and contains:



* 275 Artists
* 347 Genres
* 59 Customers
* 24 Countries
* Over 22,000 invoice line records



It is widely used for SQL, data modeling, and BI learning.



###### **Future Enhancements**



* Artist-wise and album-wise revenue analysis
* Track popularity trends
* Drill-through report pages
* Global map visualization for geographic storytelling



###### **Author**



***S. Lakshmi Tejaswi***

***This project showcases skills in data modeling, DAX, and interactive dashboard design.***

