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

**Length of a file**
length(idaho_housing$VAL[!is.na(idaho_housing$VAL) & idaho_housing$VAL==24])

