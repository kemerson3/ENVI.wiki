+ hashtag is a comment flag. Useful to write yourself notes when you dont look at a project for a while
+ rm(data_test) = remove the data. Can also clear variables/data from the environment with the broom icon
+ setwd = in terminal. This sets your working directory
+ cd = change directory in the terminal. allows you to change your wd
+ ls = in terminal. list all the files in your wd
+ install.packages("") = install packages that have unique properties and commands associated with them. Only need to do once unless you update
+ library() = loads the package you have installed for the project you are working on
+ <-      = assign a value, string, etc. appears in your environment
+ hist(file$column) = make a histogram of data using specific columns of data
+ c() = concatinate: pile data on top of each other
+ ggplot() = create a plot, graph etc of your data that you can edit and spruce up later
+ ggplot(annual, aes(x = hydro.y, y = total) ) +
      geom_bar(stat = "identity", fill = "steelblue") +
      ggtitle ("Annual Precipitation at Albasini Dam, South Africa") +
      theme(plot.title = element_text(face = "bold", size = (13), colour = "steelblue4")) +
      labs(x = "Year", y = "Annual Precipitation (mm)") +
      theme(panel.background = element_rect(fill = "white", colour = "black")) +
      theme(aspect.ratio = 1) +
      theme(axis.text = element_text(face = "plain", size = 11)) 
      theme(axis.title = element_text(face = "bold", size = 12)): Example code to make a nice bar graph in ggplot with labeled and colored axis and titles. Example from final homework.


+ file.chose() = allows you to search for a specific file when running a command
+ read_csv = read a file into Rstduio. May need to install readr package
+ head(file) = preview first few lines of data in the terminal
+ tail(file) = preview last several lines
+ mean() and sd() = mean and standard dev
+ %>% = pipe operator. more code to follow in the chunk
+ new data frame <- data frame drawing from %>%
       select(): allows to select specific columns to add to a new data frame
+ pca1 <- prcomp(df, center = TRUE, scale. = TRUE): Tool to run PCA analysis
+ summary (PCA1): Gives us all of our PCA values, rotations and loading factors
+ pca.value <- pca1$x : Gets our REGR scores from the PCA summary
+ t.test(df1, df2): runs a ttest on two sets of data
+ df$column <- ymd(df$column): part of lubridate package that organizes time
+ group_by(): allows you to group together data of interest when assigning to a new data frame
+ na.rm = TRUE: a way to remove NAs from data frames so they arent accounted for when analyzing 
+ mutate(): allows us to add new things to the data frame while not removing existing data
+ sd(): command to conduct standard deviation on a data frame
+ geom_errorbar(aes(ymin = prcp-std, ymax = prcp+std), width = .1, position = position_dodge(.9)): example of code used in the final homework to add error bars that in this case are stdeviation
+ rename(): rename a column in a data frame
+ cols_align(): align information in a column 
+  geom_histogram(binwidth = 1, fill = "steelblue"): example code to make and fill a histogram in ggplot
+ for (i in 2:ncol(baseline)) {
  if (str_detect(baseline[1,i],"%")) {
    baseline[,i] <-as.numeric(strsplit(c(baseline[[i]]), "%"))
  }
}: example of a for loop from final data project that allowed e to detect a % sign in multiple columns of my data frame and turn them into real numbers for analysis
+ wind <- array(0, dim = c(speed.bins, dir.bins))
for (t in 1:nrow(hfp)) {
  j <- ceiling(hfp$dir[t]/10)
  i <- ceiling(hfp$spd[t]/2)
  # if(k >6) { #brute force correction for speeds over 12m/s
  #   k <- 6
  # }
  wind[i,j] <- wind[i,j] + 1 : example from wind rose:HFP that turned data into an array and allowed us to brute force correct our variables when we wanted to bin our data

+ rep(): repeat
+ rose <- data.frame(): align data for ggplot to make a rose graph
+ ggplot(rose,)
+ model5=glm(pm25~april_2020 + precip, data = lincoln_daily, family = Gamma(link = "log"))
summary(model5)
confint(model5): example of a glm. family has to do with the distribution of your data. link tells us if the data is log transformed or not. Summary gives us the results of the glm. 
+ model1=lm(pm25log~april_2020 + precip, data = lincoln_daily) 
summary(model1)
confint(model1): example of a lm and how it differs from glm

