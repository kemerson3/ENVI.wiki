<u><b>R, 6-29-2021 </u></b> <br>
<b>Class Notes: </b><br>

+ RStudio Code
+ library(readr)
+ library(dplyr)
+ library(tidyr)
+ library(lubridate)

+ double equals sign is a test of equality
+ logical operators: ==, <, <=, >, >=, != is not equal

+ types of brackets:
+ () for input functions
+ [] locations
+ {} loop commands
+ for (i in 1:10) {
+ loop commands
+ %>% is our pipe command

<u><b>R, 6-29-2021 </u></b> <br>
<b>Class Notes: </b><br>
Excel and Standard Deviation
+ Mean = 1/n SUM/n* x(n) in summation notation
+ Standard deviation (S^2) = 1/n SUM/n* (Xn - m)^2 (second moment)
+ (S^3) = 1/n SUM/n* (Xn - m)^3  (3rd moment, skewness) captures skew of data like in a bell curve
+ (S^4) = 1/n SUM/n* (Xn - m)^4 (4th moment, kertosis, flatness factor)

+ Two options in excel
+ St dev.P for population standard deviation
+ St dev.S for sample which is bias corrected
+ Why are there 2 stdevs? 1-n is a bias corrected in st dev.s
+ Yi = Xi-m/s this is how you normalize data 

RStudio
+ In console: install packages e1071 and tidyverse
+ setwd("C:/Users/kjeme/downloads") in script
+ Set your data: data <- read.csv(2622217.csv) puts your data in the environment
+ Data <-read_csv("FILE NAME.csv") vs Data_test <-read_csv("FILE NAME.csv") the underscore is a newer version

+ To get to specific columns within your data, in the script type in data$TOBS (TOBS is what it is in the excel file)
+ To find mean: m <- mean(data$TOBS)
+ Gives you error essentially
+ Need to add m <- mean(data$TOBS, na.rm = TRUE)
+ This stands for the NAs or empty cells within the data
+ Run it and we get the same mean value we calculated in excel
+ To find stdev: s <- sd(data$TOBS, NA.rm = TRUE)
		
+ Because we loaded e1071 we have skewness
+ Sk <- skewness(data$TOBS, NA.rm = TRUE)
+ kr <- kurtosis(data$TOBS, NA.rm = TRUE)
+ h <- hist(data$TOBS)
+ This gives you a histogram in the plots section


<u><b>R, 6-24-2021 </u></b> <br>
<b>Class Notes: </b><br>
Create an online social media presence through:
+ ORCID: Differentiate publications and locate researchers after name changes, etc
+ LinkedIn: Up to date, important for networking and recognition during job searches and interviews
+ Research Gate, Google Scholar (claim your profile) <br>
Ctrl A = highlight the whole page

Excel
+ Split lines into multiple cells. Command > shift > down to select the data. Data tab > text to columns > fixed width or deliminated (better for titles) > Next <br>
+ Line graph X value treated as text label <br>
+ Cells have variable types (date and time, etc) that can be combined when necessary. Go to cell type, customize cells and add the two cells (A10 Date + B10 Time) <br>
+ Pivot tables: You can adjust whether you want your data as columns or rows. When you formulate a pivot table, if you want years for example as a row, you can drag and move it to a row. On pivot tables, you can adjust categories for average, max, min, etc. <br>
+ Excel can alternate and convert between metrics through formulas
+ Solver: Excel Add in. We used it to optimize the root mean square error <br>

RStudio + GitHub
+ Create an RSA Key: Tools > Global options > Git/SVN (Version control software) > Create RSA key
+ Public Key and private key are different. Give public key to GitHub to link RStudio and GitHub
+ RStudio # is a comment flag to leave notes for yourself or others and wont be read by the program. Ctrl + enter will run the code and give the output
+ Code in RStudio can be saved to GitHub by committing it. This ensures the code will be saved in a secondary area, can be shared via a repository and sent to collaborators and is very useful for when different versions of RStudio comes out

<u><b>R, 6-22-2021 </u></b> <br>
<b>Class Notes: </b><br>
+ Alt text requirements in word for pictures that are useful for visually impaired
+ Ctrl + directional arrow in excel takes you to the break in the data. Hold shift as well to highlight the entirety of the data
+ If statement: Dollar sign prevents cursor from going down when you fill
+ When needed, you can rename cells by clicking on the upper right hand box where the highlighted cell name appears (i.e. cell J30 can be renamed, and the new name can be incorporated when using that cell in a function)
+ Google yourself: chances are, your future employer will and it is useful going into an interview.

