**dplyr is a fast and powerful R package**
**work with tabular data from a variety of sources,including data frames, data tables, databases and multidimensional arrays.**

**Store csv file into variable**
path2csv

**Read Csv file**
read.csv(path2csv, stringsAsFactors = FALSE)

**Look at dimensions of variable**
dim()

**Look at the package version**
packageVersion("dplyr")

**remove the original data frame from your workspace**
rm("mydf")

**Functions**
select(), filter(), arrange(), mutate(), and summarize()

**select()**
select(cran, ip_id, package, country)

**Create a sequence of numbers**
5:30

**Create a sequence of columns**
select(cran, r_arch:country)