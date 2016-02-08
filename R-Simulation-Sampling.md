```
#Setting probablity for outcome of a event
Email_outcome_Probablity<-c(.2,.65,.1,.05)

#generating 20000 outcome of email sent 
INTRCTN_STATUS_CD<-sample(c("Open","Sent","Unsubscribed","Undeliverable"),
                          size = 20000,
                          prob = Email_outcome_Probablity,
                          replace = TRUE)
#Load data from a file
zip<-read.csv("zipcode.csv")
head(zip)

#sample with replacement to generate data
zip_sample<-sample(zip$zip,size = 20000,replace = TRUE)

# writing data
emailkpi_zip<-data.frame(INTRCTN_STATUS_CD,zip_sample)
write.csv(emailkpi_zip,"emailkpi_zip.csv")