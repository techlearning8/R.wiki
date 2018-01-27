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