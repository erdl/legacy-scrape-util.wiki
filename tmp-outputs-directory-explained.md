## 4. `tmp/outputs`
`tmp/outputs` : serves as "archive" of csv files that were inserted into the database **successfully**. There is a csv file for each project, for each time period, that scrape-util ran. These csv files represent entire batches of data inserted into the database per project, therefore in the case of occupant-query, the csv files are not split up based on the survey URL. 

The file name is in the format `export-<unixtimestamp>.csv`

We currently are not sure whether or not the time stamp is used from the `state` files located in the `tmp/projects/<projectname>/` OR if it is the current time stamp when the csv file was created. The following segments of code is used to write output csv files. 

https://github.com/erdl/legacy-scrape-util/blob/2c4a718e3697cfef84493cdb1245baeb0d3b4693/src/export/csv.py#L9-L34

The timestamp used in the name of the file will be the current line as declared in line 32 (`time.time()`) of the `setup` function.