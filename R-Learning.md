To get started with R:   Refer: https://github.com/jaredlander/LiveJanuary2018  
Download the resource as zip    
Open Project in R studio as the same working directory    
Install Packages:    
{{{packages <- c('coefplot', 'data.world', 'DBI', 'ggthemes', 'jsonlite', 
              'rprojroot', 'RSQLite', 'tidyverse', 'UsingR')
install.packages(packages)}}}

Navigate to data folder    
Run the command to copy the data from dataworld site to data folder:     
source('prep/DownloadData.r')
### 
Load the files:
First add the package - readr  
`library(readr) `  
CSV file -  
`read_csv('FilePath')`  
Example:
`library(readr)  
tomato <- read_csv('data/TomatoFirst.csv')  
tomato`  

Excel file-
`library(readxl)`
Example:
`library(readxl)  
exlFileRead <- read_excel('data/ExcelExample.xlsx',sheet = 'Wine')  
exlFileRead`  


### Functions( Name of function<-function(argument){})

***

`sayhello <- function()  
{
    print('Hello! World')  
}

sayhello()`  

### How to create graph using ggplot2
***
> 1. Install package ggplot2 and load the dataset diamonds  
`library(ggplot2)`  
`data(diamonds, package='ggplot2')`  

> 2. Set the cordinate(x and Y axis for graph with parameter)  
`ggplot(diamonds, aes(x=carat, y=price))`  

> 3.  Fill the measurement type in graph using this- geom_point() for drawing point  
`ggplot(diamonds, aes(x=carat, y=price)) + geom_point()`  
_Note: Remember ggplot2 is package but ggplot is function  _  
aes function creates the graph or color based up on dataset column  values  

> 4. Color coded by cut column values and shape coded by cut of dataset

`ggplot(diamonds, aes(x=carat, y=price, color=cut)) + geom_point(aes(shape=cut))`

> 5. If aes function is applied inside ggplot function, it will be applied for all column but if aes functiona is applied under geom_ then it will be applicable only for the argument under geom_(aes(argument))  
`ggplot(diamonds, aes(x=carat, y=price)) + geom_point() + geom_smooth(aes(color=cut))`

> 6. Create split pane(graph) of all the cut value separately   
`ggplot(diamonds, aes(x=carat, y=price, color=cut)) + geom_point() + facet_wrap( ~ cut)`


### Creating histogram(Bar)
***
**No need to mention the x-axis while creating histogram as y ordinates gets created automatically based up on frequency**  
`ggplot(diamonds, aes(x=price)) + geom_histogram()`  

**Creating histogram with diving the count(pointer) by 50 percent (e.g:- if distribution is 0,500,1000 and need to make 0,250,500,650,1000)**  
`ggplot(diamonds, aes(x=price)) + geom_histogram(bins=50)`  

**Fill the color based up on column- cut**  
`ggplot(diamonds, aes(x=price)) + geom_histogram(bins=50, aes(fill=cut))`


### Creating density(Curve)  
***

`ggplot(diamonds, aes(x=price)) + geom_density()`  
**All graph line color as red and fill as blue**  
`ggplot(diamonds, aes(x=price)) + geom_density(color='red', fill='blue')`
