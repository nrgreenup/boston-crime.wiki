# Boston Crime Analyses
The following report provides a detailed description of my analyses of Boston crime rates. To obtain the files used for analysis, see the [repository home page](https://github.com/nrgreenup/boston-crime).

## Brief background
These analyses served as the basis for the final project I submitted for a graduate-level Geographic Information Systems (GIS) course at Indiana University. I was primarily interested in examining the spatial distribution of crime in Boston as well as the correlates of crime rates. Drawing on prior research, I began the project with the following hypotheses:
   + The proportion of the population that is white is negatively associated with crime rates (Liska & Bellair 1995; Blau 
     & Blau 1982; Braithwaite 1979)
   + Median income is negatively associated with crime rates (Gould et al. 2002; Levitt 1999)

## Data Sources 
Data for these analyses come from multiple sources. The [shapefiles](https://www.census.gov/geo/maps-data/data/tiger-line.html) (geospatial boundaries) for Boston census tracts are taken from US Census Bureau, as are [demographic data](https://factfinder.census.gov/faces/nav/jsf/pages/searchresults.xhtml?refresh=t) for each tract. Crime data is taken from the [City of Boston](https://data.boston.gov/dataset/crime-incident-reports-august-2015-to-date-source-new-system). The crime data includes detailed information for all criminal incidents the Boston Police Department responded to from August 2015 until April 2018, including the latitude and longitude where the incident occurred.

## Analyses
### Data Cleaning
To prepare for analysis, I began by cleaning the crime data. Because of computer hardware and software limitations, I reduced the number of cases by selecting 20 different types of criminal incidents, keeping only those cases that **did not** contain missing values for latitude and longitude.
```{r}
# Load dplyr package
library(dpylr)

# Read in data
crime <- read.csv("data-crime_incidents.csv")

# Remove observations with missing information (N/A)
crime <- na.omit(crime)

# Remove observations with missing spatial information (missing latitude or longitude coded as -1)
crime_filtered <- filter(crime, crime$Lat > -1 & crime$Long < -1)

# Specify crimes of interest for analysis
crimes_interested <- c("Auto Theft", "Aggravated Assault", "Larceny From Motor Vehicle",
                       "Larceny", "Drug Violation", "Robbery",
                       "Simple Assault", "Residential Burglary",
                       "Firearm Violations", "Homicide", "HOME INVASION",
                       "Offenses Against Child / Family", "Other Burglary", "Commercial Burglary",
                       "Criminal Harassment", "Explosives", "HUMAN TRAFFICKING", "Manslaughter",
                       "Burglary - No Property Taken", "Arson")

# Keep only observations with crimes of interest
crime_clean <- crime_filtered[crime_filtered$OFFENSE_CODE_GROUP %in% crimes_interested,]

# Ensure that only the 20 crimes of interest are included
unique(crime_clean$OFFENSE_CODE_GROUP)

# Export data
write.csv(crime_clean, "data-crime_incidents_cleaned.csv")
```

### ArcGIS Analyses
After cleaning the crime data, I [imported](http://desktop.arcgis.com/en/arcmap/10.3/map/working-with-layers/adding-x-y-coordinate-data-as-a-layer.htm) the XY point locations into ArcGIS. Using ArcGIS' [select by location tool](http://desktop.arcgis.com/en/arcmap/10.3/map/working-with-layers/using-select-by-location.htm), I then intersected the crime point data with the Census tract shapefiles, providing the number of criminal incidents in each census tract. Next, I joined in the population size, racial composition, and median income for each census tract. After normalizing the crime count data by population size to obtain crime rates (i.e. crimes per capita), I created 3 choropleth maps that depict the crime rates, racial composition, and median income of each census tract in Boston.

![](https://github.com/nrgreenup/boston-crime/blob/master/map-crime_race_income.jpg)

### R Analyses
A visual examination of the choropleth maps hints toward the conclusion that crime rates are negatively associated with both the percent of an area that is White (hereinafter, racial composition) and median income. To further examine this, I examine scatterplots of racial composition and median income as predictors of crime rates. I create these using `ggplot2` (below code is example):

```{r}
cor(crime$crime_norm, crime$Percent_White)
crime_plot_race_unfiltered_xRACE <-ggplot(crime, aes(x = crime$Percent_White, y = crime$crime_norm)) +
  geom_point(col = "red") +
  geom_smooth(method = "lm") +
  labs(title ="Crimes per Capita by Racial Composition", caption = "Correlation = -0.039", x = "Percent White", y = "Crimes per Capita") +
  theme(plot.title = element_text(hjust = 0.5)) 
print(crime_plot_race_unfiltered_xRACE)
ggsave("plot-crime_unfiltered_xRACE.png" , width = 5, height = 5)
```

<img src="https://github.com/nrgreenup/boston-crime/blob/master/plot-crime_unfiltered_xRACE.png" width="350"> <img src="https://github.com/nrgreenup/boston-crime/blob/master/plot-crime_unfiltered_xINCOME.png" width="350">

It is clear in both instances that the regression line is heavily influenced by a few outlying observations. For instance, Census Tract 9818 has the highest observed crime rate at nearly 2 crimes per capita. However, the area is largely non-residential (only 53 residents). Every resident is non-Hispanic white and the median income is just shy of $200,000. Thus, though for most of the data there appears to be a downward linear trend, outliers like this influence the linear trend line. To account for this, I next look at those observations where crimes per capita is less than 0.5. Once these outliers are accounted for, there appears to be a clear negative association between crime rates and both racial composition and median income.

<img src="https://github.com/nrgreenup/boston-crime/blob/master/plot-crime_filtered_xRACE.png" width="400"> <img src="https://github.com/nrgreenup/boston-crime/blob/master/plot-crime_filtered_xINCOME.png" width="400">