Welcome to the R-Basics wiki!

`data<-read.csv("train.csv")

str(data)
summary(data)
boxplot(data)

for(i in 1:5){
  boxplot(data[,i])
  png(paste(names(data)[i],"jpg",sep="."))
  dev.off()
  print(i)
}
`
