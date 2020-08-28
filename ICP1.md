## Biga Data analytics - ICP1 <br/>
**Source Data**:<br/>
[Data](https://github.com/charantej224/BigDataAnalytics/blob/master/icp1/Data/Data.csv)
***
### Data Analysis 1 : Co-related Features <br/> 
***
_**Introduction**_<br/><br/>
Corelated features are values those of which can influence the results are derived. There are two types of correlation positive and negative correlation. Understanding co-relation is important part of data analysis as it tells us how important a specific feature is to achieve a certain outcome. As part of first analysis, I have applied statistical techniques to bring out co-relation between features and plot them with a heat map. 
Heatmap is a graphical representation of the data with color coding to represent different values. <br/><br/>
_**Code**_<br/><br/>
![](https://github.com/charantej224/BigDataAnalytics/blob/master/icp1/screenprint/co-relation-code.png) <br/>
_**Results**_<br/><br/>
![](https://github.com/charantej224/BigDataAnalytics/blob/master/icp1/plots/correlation_features.png)<br/>
_**Conclusion**_<br/>
* a few of co-relation feature as we see from the heat map are not very strong when compared with target the diagnosis.
*  fractual_dimension_mean,fractual_dimension_se, texture_se are few of the postive correlated features but are relatively weak individually to contribute to the result.
***
### Data Analysis 2 : PCA and Cluster Analysis <br/>
***
_**Introduction**_<br/><br/>
KMeans clustering in one the machine learning algorithms which identifies clusters based on the data features. This technique helps us to identify the grouping of data with certain features. For example, our expectation in a binary classification is that we would have two clusters, but when projected and visualized correctly, we might find more number of clusters based on the data.<br/><br/>
Principle component analysis helps us to reduce the dimensions of the data. When the data is complex with multiple dimensions it not only complicated the model but also enables a chance of confusion for the model due to mere presence of multiple data. So Principle component analysis can be applied to a meaningful data with multiple dimensions to reduce to fewer dimensions making the model more simple yet powerful for predictive modeling. 

_**Code**_<br/><br/>
![](https://github.com/charantej224/BigDataAnalytics/blob/master/icp1/screenprint/k-means_clustering.png) <br/>
![](https://github.com/charantej224/BigDataAnalytics/blob/master/icp1/screenprint/PCA_code.png) <br/>
_**Results**_<br/><br/>
![](https://github.com/charantej224/BigDataAnalytics/blob/master/icp1/plots/kmeans-cluster-analysis.png) <br/>
![](https://github.com/charantej224/BigDataAnalytics/blob/master/icp1/plots/principle_component_analysis.png) <br/>

_**Conclusion**_<br/>
* the data shows the classification is binary its between M and B, but when put through clustering technique, 2 seems to be a number of cluster, but still 4 clusters seemed better number of cluster for the given data. This implies, the data within itself has a possibility of deviation from the just binary classification.
* On reduction of dimensions from about 30 features by PCA into two features, the data seemed to be more organised and separated by clear line of difference. This shows PCA has been effective on this data and can be employed while considering the predictive modelling. 
***
### Data Analysis 3 : Statistical Analysis  <br/>
***
_**Introduction**_<br/><br/>
Statistical analysis on the foundational terms is the analysis based on the mean, sum, count and standard deviations. These are simple calculations yet powerful. So performing mean over the features grouped by class can give us powerful insights. However, the foundational analysis can be considered along with other analysis to take a cumulative decision about the data. Without considerations from other anlaysis, mean based analyis would quickly endup as pitfall.<br/><br/>
_**Code**_<br/><br/>
![](https://github.com/charantej224/BigDataAnalytics/blob/master/icp1/screenprint/mean_based_analysis.png) <br/>
_**Results**_<br/><br/>
![](https://github.com/charantej224/BigDataAnalytics/blob/master/icp1/plots/mean_graph.png) <br/>
_**Conclusion**_<br/><br/>
* On basis of the analysis on the mean of the features, area_mean,area_se and area_worst are the highest values which shows significance difference between B and M types of cancers.
* In terms of mean the a number of values are in-significant, but it also means that these values can be in-significant in terms of values but not really insignificant for the co-relation (that is possibility that these values can only be between 0 and 1 for instance, But doesn't mean they are useless feature).
* the above point is one such pitfall which identifies issues with mean.

***
## Learning & Issues<br/>
***
* ability to analyse Data by Co-relation, PCA, Clustering and mean.
* No issues found during analysis or execution of the data.
***
## References<br/>
***
https://en.wikipedia.org/wiki/Principal_component_analysis#:~:text=Principal%20component%20analysis%20(PCA)%20is,components%20and%20ignoring%20the%20rest.