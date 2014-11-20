The available TCEQ data have been processed and selected before their use, as a result of going through the Hadoop pipeline. This document summarizes what conditions must occur for a data to be considered valid.

1. First, the data acquired at 5 minutes interval are averaged to form hourly values. An hour must include at least 8/12 (66%) valid data for its average value to be computed. If less data are present, the hour is marked with an unrealistic value (999999999.99).

2. Before the next processing step (either 8 hour average or maximum value search), each day must be validated. A day is valid and can be used for further processing if it contains at least 75% of valid hourly data (meaning at least 18 out of 24 hours). If this condition is not verified, the day is discharged.

3. The hourly average values can be used to compute 8 hours average. In this operation, 2 scenarios are possible, as prescribed by the EPA recommendations:
   * in the 8 hours window, 6 or more data are available. In this case, the value is computed as simple average    
     of the present data.
   * in the 8 hours window, less than 6 data are available. In this case, missing data are substituted with the   
     Minimum Detectable Level (MDL), set at 0.1, and the average is computed.

