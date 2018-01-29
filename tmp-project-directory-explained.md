## 6. `tmp/projects`

Each project contains a main `config.toml` which directs scrape-util's execution for that specific project. The toml file may be split up into separate files for organizational purposes. A `state-files` folder is also present which holds toml files containing the most recent timestamp that represents when scrape-util last ran for a given sensor. 

The current project layout is as follows:

![scrape_util_layout 1](https://user-images.githubusercontent.com/19616012/34425794-9210d3ea-ebd3-11e7-83e7-235c048740e2.png)