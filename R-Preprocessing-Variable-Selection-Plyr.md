```
# Set working directory
setwd("D:\\data\\")

#load train and test data
train<-read.csv("train.csv")
test<-read.csv("test.csv")

# Inspect data
head(train)

# Create histogram
hist(train$Response)

# Create factor varibale for response
train$Response<-factor(train$Response,ordered=TRUE)

# generate summary statistics
summary(train$Response)

# Plot barchart for Response
plot(train$Response)

# Load dplyr library
library(dplyr)

# Varibale selection based on name of column as InsuredInfo
InsuredInfo<-select(train,starts_with("InsuredInfo"))
# Creating factor variobale for above data
InsuredInfo<-mutate_each(InsuredInfo,funs(factor))

# Repeate above activity
Medical_History<-select(train,starts_with("Medical_History"))
Medical_History_D<-Medical_History[,c(1,10,15,24,32)]
Medical_History_N<-Medical_History[,-c(1,10,15,24,32)]
Medical_History_N<-mutate_each(Medical_History_N,funs(factor))

Product_Info<- select(train,starts_with("Product_Info"))
Product_Info_N<-mutate_each(Product_Info[,-4],funs(factor))
Product_Info_C<-Product_Info[,4]

Medical_Keyword<-select(train,starts_with("Medical_Keyword"))
Medical_Keyword<-mutate(Medical_Keyword,funs(factor))

Employment_Info<-select(train,starts_with("Employment_Info"))
Employment_Info_C<-Employment_Info[,c(1,4,6)]
Employment_Info_N<-Employment_Info[,-c(1,4,6)]
mutate_reach(Employment_Info_N,)

summary(Product_Info)
summary(InsuredInfo)

