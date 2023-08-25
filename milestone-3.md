## ASCII error in milestone2

I fixed the import error mentioned in the README in milestone2. It was due to the ASCII Code imcompatibility. Here are the steps that I took:

- go to [hexit.it](https://hexed.it/) and open the csv file
- change all occurrences of the curly single quotes and curly double quotes to  straight quotes or double quotes
- save the file

## changes in plan from milestone2

Some changes of data pre-processing from milestone2:

- changed all "-" entries to "null"
- renamed all columns because it's hard to process spaced names (like "company name" instead of "company_name" in MySQL)
- moved the step of parsing composite attributes (namely, the `City` column in `city_salary.csv`) to pre-processing
- dropped the `m_cap` column in `company_finance`
- found and deleted 3 duplicates in `f500_cleaned.csv`

These changes have been updated in [plan.md](/plan.md).


## implementation

To implement the schema of the database from the EER diagram, I used the forward engineering feature in MySQL Workbench. You can find the sql file [here](init.sql).

To import the data from the csv files, I used the Table Data import Wizard.

To import the data into my database, I followed the Post-import Manipulation process explained in [plan.md](/plan.md).

I wrote [a python script](/brief.py) with the help of ChatGPT to write the DESCRIBE outputs of all the tables to [a txt file](/describes.txt) and write the columns and the first five rows of each table to [another txt file](/first_five_rows.txt). I believe this is more straightforward than uploading a dozen screenshots. Please note that I have omitted my password in the python script for safety reasons.
