Welcome to the exercise wiki!
![](https://raw.githubusercontent.com/dorigabay/ExData_Plotting1/c76c3d6d7d7ef58f9568090c364c1854e161532c/plot1.png)
plot1.
data <- read.table("household_power_consumption.txt", header=T, sep=";")
data = data[data$Date=="1/2/2007"|data$Date=="2/2/2007",]
data$date_time = paste(data$Date,data$Time)
data$date_time = strptime(data$date_time,"%d/%m/%Y %H:%M:%S")

png(filename="plot1.png",width = 480, height = 480)
hist(as.numeric(data$Global_active_power),col = "red",xlab="Global Active Power (kilowatts)",main="Global Active Power")
dev.off()


