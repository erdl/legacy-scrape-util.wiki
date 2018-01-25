# WORK IN PROGRESS...

# Scrape-Util Layout

Scrape-util is currently implemented to handle data derived from three types of projects:
1. egauge & webctrl
2. hobo
3. survey_display

### Index
1. `tmp/`
2. `tmp/archive`
3. `tmp/errors`
4. `tmp/outputs`
5. `tmp/<some-project>`
6. `tmp/projects`
7. Reference Diagrams

## 1. `tmp/`

The `tmp` directory contains folders for storing _data_ and _information_ output by the program. It also contains a _projects_ folder, which contains configuration and state files for each individual project. The current layout of the `tmp` directory is as follows:

```
├── archive
│   ├── occupant-query
│   └── uhm-frog
├── dhhl-hobo-u12
│   ├── archive
│   ├── errors
│   ├── inputs
│   └── raws
├── errors
│   ├── dhhl-hobo-u12
│   ├── hobo-u12
│   └── occupant-query
├── hobo-u12
│   ├── ABOUT.md
│   ├── archive
│   ├── errors
│   ├── inputs
│   ├── outputs
│   └── raws
├── outputs
│   ├── dhhl
│   ├── dhhl-hobo-u12
│   ├── marine-center-egauge
│   ├── maui-egauge
│   ├── occupant-query
│   └── uhm-frog
└── projects -> /var/local/csbcd-configs/scrape-util-projects
    ├── dhhl
    ├── dhhl-hobo-u12
    ├── hobo-u12
    ├── marine-center-egauge
    ├── maui-egauge
    ├── occupant-query
    └── uhm-frog
```
Further information on the `tmp/` directory can be found in this [README](https://github.com/erdl/legacy-scrape-util/tree/master/tmp) left by the source code's previous author. 

## 2. `tmp/archive`

`tmp/archive/occupant-query` : This folder contains one csv file per URL that is used by the `survey_display` program. 

`tmp/archive/uhm-frog` : Currently unsure about how this is being used. Files here have the following naming format: `filter-<unixtimestamp>.csv`
The contents of the file look like this:
```
node,name,unit,timestamp,value
frog-2,solar-1,kWh,1515100330.0,0.0
frog-2,window-actuators,kWh,1515100330.0,0.0
frog-2,building-services,kW,1515100330.0,0.0
frog-2,building-services-it-avg,kW,1515100330.0,0.0
frog-2,duct-return-temp,F,1515100390.0,77.8
...
```
**There is no raw archived data for projects deriving data from egauge or webctrl API.** In the case of egauges, data does not live on the device forever. With webctrl, we may be able to retrieve "raw" data if the database (not ours) is configured to retain its data longer than a year. 

These archived files in `tmp/archive/uhm-frog` consist of rows that have been filtered out. This can include duplicates. See https://github.com/erdl/legacy-scrape-util/blob/2c4a718e3697cfef84493cdb1245baeb0d3b4693/src/core/file_utils.py#L134-L142


## 3. `tmp/errors`
`tmp/errors` : this currently holds **runtime** errors output by the program. There currently aren't any for egauge and webctrl projects, however we expect them to be here. These segments of code displays that. 

https://github.com/erdl/legacy-scrape-util/blob/2c4a718e3697cfef84493cdb1245baeb0d3b4693/src/core/error_utils.py#L55-L60

https://github.com/erdl/legacy-scrape-util/blob/2c4a718e3697cfef84493cdb1245baeb0d3b4693/src/core/error_utils.py#L37-L53

## 4. `tmp/outputs`
`tmp/outputs` : serves as "archive" of csv files that were inserted into the database **successfully**. There is a csv file for each project, for each time period, that scrape-util ran. These csv files represent entire batches of data inserted into the database per project, therefore in the case of occupant-query, the csv files are not split up based on the survey URL. 

The file name is in the format `export-<unixtimestamp>.csv`

We currently are not sure whether or not the time stamp is used from the `state` files located in the `tmp/projects/<projectname>/` OR if it is the current time stamp when the csv file was created. The following segments of code is used to write output csv files. 

https://github.com/erdl/legacy-scrape-util/blob/2c4a718e3697cfef84493cdb1245baeb0d3b4693/src/export/csv.py#L9-L34

The timestamp used in the name of the file will be the current line as declared in line 32 (`time.time()`) of the `setup` function. 

## 5. `tmp/<some-project>`

The `tmp/` directory contains two project folders: `dhhl-hobo-u12` and `hobo-u12`

`dhhl-hobo-u12` is laid out as follows:
```
├── dhhl-hobo-u12
│   ├── archive
│   ├── errors
│   ├── inputs
│   └── raws
```
`hobo-u12` is laid out as follows:
```
├── hobo-u12
│   ├── ABOUT.md
│   ├── archive
│   ├── errors
│   ├── inputs
│   ├── outputs
│   └── raws
```

`tmp/<projectname>/inputs` : this is where hobo input data needs to be placed for the current configuration of scrape-util to consume it

`tmp/<projectname>/archive` : after scrape-util has consumed the data, it will remove it from the `inputs` folder and place it in here so that the same data isn't read in again on the next run of the program

`tmp/<projectname>/outputs` : nothing is here, output actually goes to `tmp/outputs` 

`tmp/<projectname>/errors`: data failed to be inserted will end up here. Unlike `tmp/errors`, which contains runtime error logs, `tmp/<projectname>/errors` contains rows failed to be inserted...

`tmp/<projectname>/raws` : currently nothing is here and the `tmp/<projectname>/archive` actually serves the purpose of a raw archive

## 6. `tmp/projects`

Each project contains a main `config.toml` which directs scrape-util's execution for that specific project. The toml file may be split up into separate files for organizational purposes. A `state-files` folder is also present which holds toml files containing the most recent timestamp that represents when scrape-util last ran for a given sensor. 

The current project layout is as follows:

![scrape_util_layout 1](https://user-images.githubusercontent.com/19616012/34425794-9210d3ea-ebd3-11e7-83e7-235c048740e2.png)

## 7. Reference Diagrams 

### program execution flow
![scrape_util_diagram](https://user-images.githubusercontent.com/19616012/34898780-f94966c8-f798-11e7-964c-493372dce486.png)

### overview of `tmp/` folder semantics
![folder_semantics 1](https://user-images.githubusercontent.com/19616012/35413509-c1040946-01c3-11e8-909a-aae59bd03623.png)
