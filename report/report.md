# Report portion for Assignment 2

## Q1, part a

For this section, I decided on both approaches based on the type of missing value. For the missing values within the Mileage and Seats columns, I decided to drop rows missing these values. This is useful information that the buyer would like to know, and for our use case, a missing result is not ideal and removing these records is the best path forward. For the missing values within the New_Price column (also known as the target), I decided imputing with the mean as the best option. I chose this since after removing the previous records, the remaining were entirely resulting from this column missing a value. Additionally, it made up for almost 5 thousand records, which if we dropped would be a huge loss for our dataset.

## Q2, part c

The graphs across the whole sample set shows a lot about the general dataset. Since we wanted to grab various samples using the bootstrap method we were able to then gather a full understanding of the data. With the histograms we are able to see for all except the percentile there is a normal curve. I noticed that within the std deviation there is a slight skew right across our 500 samples, meaning higher average std deviation across the data, which is interesting. For the means, it is almost entirely balanced into a normal curve as opposed to the others. The percentile histogram shows that most of the medians are 70 and 72 across the dataset which matches percisely with the original dataset, reinforcing that statistic.