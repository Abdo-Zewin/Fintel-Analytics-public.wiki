# *** Detailed step by step implementation ***

## Step 1:

* Create a google sheet with a tab called “currencies” or something similar
* All you need are 3 columns; “currency_from”, “currency_to”, “value”
* Fill in the first 2 columns with the currency pairs you need, ex. “USD”, “EUR”
* In the value column, use google sheet’s GOOGLEFINANCE function to retrieve the current exchange rate, ex. `GOOGLEFINANCE("currency:"&CONCAT(A2,B2)))` where A2 is “USD” and B2 is “EUR”

<img width="499" alt="image" src="https://github.com/user-attachments/assets/946fb24f-b56d-4cb2-ae21-80e9c8091193" />


## Step 2:

* Create a table in your data warehouse to store the fx data either using DDL or your cloud warehouse’s UI. If you’re using BigQuery you can do so by going to BigQuery > Studio > select the 3 dots next to your dataset and click on “create table”
* Name your table "fx_currencies" or something similar
* Add 4 fields under the schema section
* * Field name: currency_from, Type: String, Mode: Nullable, Max length: 3
* * Field name: currency_to, Type: String, Mode: Nullable, Max length: 3
* * Field name: value, Type: Float, Mode: Nullable
* * Field name: ingestion_timestamp, Type: timestamp, Mode: Nullable
* Click on create table

![Screenshot 2025-01-17 140601](https://github.com/user-attachments/assets/cdca1e98-2724-444d-a04f-564249348045)


## Step 3:

* Back to the google sheet, go to Extensions > App Script
* Copy paste the code [here](https://github.com/Abdo-Zewin/Fintel-Analytics-public/blob/main/export_to_bigquery.js) into the script UI
* Fill in lines 3-6 with your tab name on the google sheet as well as your own project, dataset, and table info from BigQuery
* Go to “Services” on the left side of the screen, click on the + sign
* * Search for “BigQuery” and add it to your services
* Run the script and ensure it is successful

## Step 4:

* While on the App script window, go to the triggers section on the left of the screen
* Click on “Add Trigger”
* * Choose the function to run “exportToBigQuery”
* * Select event source > time-driven
* * Choose how often you want the script to run and push data to your BigQuery table. You should not choose a high frequency of runs unless you really need it.
* * * _****Keep in mind, Google’s limitation on API calls and your cloud storage costs****_

## Step 5:

* Go back to your BigQuery table and query it to make sure data is correctly populating
* Integrate your new FX data into your existing data models

<img width="673" alt="Screenshot 2025-01-17 143051" src="https://github.com/user-attachments/assets/4e8f4c14-44ab-493d-9179-99b55e81d904" />


