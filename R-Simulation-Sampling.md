```
#Setting probablity for outcome of a event
outcome_Probablity<-c(.2,.65,.1,.05)

#generating 20000 outcome of email sent 
outcome<-sample(c("Open","Sent","Unsubscribed","Undeliverable"),
                          size = 20000,
                          prob = Email_outcome_Probablity,
                          replace = TRUE)
#Load data from a file
zip<-read.csv("zipcode.csv")
head(zip)

#sample with replacement to generate data
zip_sample<-sample(zip$zip,size = 20000,replace = TRUE)

#Creating 10 cmapaign ID and sample it to generate 20000 data points
promo_id<-sample(1101:1110,
                           size = 20000,
                         replace = TRUE)
#Create 20000 end dates
enddate<-rep(as.Date("2015-06-15"),20000)