```
# loading the data

data(mtcars)

# printing the first 5 rows
head(mtcars)

#Attaching the data for analysis
attach(mtcars)

#Scatter plot for the data to identify the relation ship
plot(mpg,am)

#running the linera model on whole data set
lm1<-lm(mpg~cyl+disp+hp+drat+wt+qsec+as.factor(vs)+as.factor(am)+gear+carb,data=mtcars)

#Printing summary
summary(lm1)

#Running regression with transimission as factor variable
lm2<-lm(mpg~as.factor(am),data=mtcars)

#Automatic transmission has impact on mpg and there is
#avverage 7.245 miles per gallon more performance for movement
# to a automatic transimmision

summary(lm2)

#anova to confirm the model is significant
anova(lm2)

#confidence interval for the estimate
confint(lm2)

#other plots on the data
plot(lm2)






