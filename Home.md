Welcome to the GettingAndCleaningData wiki!

**Setting up a directory**
`setwd("")`

**Sending a url file in a variable**
`fileURL <- "..."`

**Download URL file on internet**
`download.file(url=fileUrl,destfile="idaho_housing.csv",mode="w",method="curl")`

**List Files**
`list.files(".")`

**Send csv file into variable**
mydata <- read.csv("idaho_housing.csv")
head(mydata)

**Find data above one value = Length of a file**
length(mydata$VAL[!is.na(mydata$VAL) & mydata$VAL==24])

**Install packages**
install.packages("....")

**Tidy data Principles **
Tidy data has one observation per row.
Each tidy data table contains information about only one type of observation.
Each variable in a tidy data set has been transformed to be interpretable.
Tidy data has one variable per column.

**Load xlxs library**
library(xlxsjars)

**install xlxs library**
install.packages("xlsxjars")