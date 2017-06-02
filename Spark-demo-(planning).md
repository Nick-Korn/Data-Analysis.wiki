# Spark demo planning and explanation

## Goals of the demo

 * Analyzing  historical weather data with spark 
 * Learning the usage of spark

## About data

The data that will be used in the spark demo: 
 * Data includes a years worth of weather data
 * Data was acquired from [Finnish Meteorological Institute (FMI)](https://en.ilmatieteenlaitos.fi/open-data)
 * The data was first acquired in XML format, then parsed and reformatted to .json with [this script](https://github.com/Nick-Korn/Data-Analysis/blob/master/scripts/xml_parsing.py)
 * Five types of data was found useful:
   * rrday = amount of rain(?) per day 
   * tday = days average temperature 
   * tmin = lowest temperature reading of the day  
   * tmax = highest temperature reading of the day and snow = the amount of snow per day
   * snow = the amount of snow per day

## Drafts for demo (analysis with spark)

What things could be analyzed: 
 * Amount, types, days and time frame of observations
 * Few different time frames
 * Value specific things
   * highest and lowest temps
   * average temps of months and the year
   * amount of snow/rain per month
   * average of snow/rain in instances where value +x amount
   * days when it snowed/rained
