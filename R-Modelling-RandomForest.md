```
# Loading Plotting library
library("ggplot2")

# Reading csv data
data<-read.csv("train.csv")
test<-read.csv("test.csv")

# Getting data summary
summary(data)
names(data)
head(test)
str(data)

# Creating factor variables for train
for(i in 12:55){
data[,i]<-as.factor(data[,i])
print(i)
}

# Creating factor variables for test
for(i in 12:55){
  test[,i]<-as.factor(test[,i])
  print(i)
}

# Running Randomforest algorithm
trainrf<-randomForest(as.factor(Cover_Type)~.-Soil_Type15-Soil_Type7
                      ,data=data,mtry=10,ntree=500,do.trace=10)
summary(trainrf)

#getting varibale importance plot
varImpPlot(trainrf)

#Getting tree size
treesize(trainrf)

#Getting varibale importance
importance(trainrf)

#Making prediction
pred<-predict(trainrf,test,type="prob")

#Writing results
write.csv(pred,"fst.csv")








