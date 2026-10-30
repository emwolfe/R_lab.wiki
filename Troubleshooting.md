Troubleshooting common errors:

|Error|Meaning|Solution|
|:----|:-------------|:--------------------------------------|
|`Error: object 'Elwha_data' not found`|The object does not exist. This may be due to not having created the object yet, or misspelling the object's name.|Try rerunning line 121 in the `load_data` chunk. If the chunk was edited, check the spelling.|
|`Error: could not find function "%>%"`|The function %>% is not available because the `dplyr` library that contains it has not been installed and/or loaded.|Try rerunning the `load_libraries` chunk.|
|`Error: could not find function "ggplot"`|The function named `ggplot` is not available because the `ggplot2` library that contains it has not been installed and/or loaded.|Try rerunning the `load_libraries` chunk.|
|`Error in plot.window(...) : need finite 'xlim' values...`|The independent variable you are trying to plot is not as factor.|Try rerunning the `factor_dam` and `factor_site` chunks.|
