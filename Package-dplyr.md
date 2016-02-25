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

filter(variable, condition on columns)

remove column
select(variable, -XXXx)


**R represents missing values with NA and these missing values can be detected using the is.na() function.**
 **is.na()**
 !is.na(c(3, 5, NA, 10))

**arrange()**
ascendant
arrange(cran2, ip_id)

desc

**add columns**
mutate(cran3, size_mb = size / 2^20)

**summarize**
summarize(cran, avg_bytes = mean(size))

**View()**

group_by()

value of 'count' that splits the data into the top 1% and bottom 99% of packages based on total downloads.
quantile(pack_sum$count, probs = 0.99)


Specifically, tidy data satisfies three conditions:
| 
| 1) Each variable forms a column
| 
| 2) Each observation forms a row
| 
| 3) Each type of observational unit forms a table
Every column contains a different variable

Messy Data
2: Variables are stored in both rows and columns
3: A single observational unit is stored in multiple tables
4: Multiple types of observational units are stored in the same table
5: Multiple variables are stored in one column
6: Every column contains a different variable



spread(), which will allow us to turn the values of the test column, midterm and final, into column headers (i.e. variables).

