The micro-clustering phase is the online statistical data collection portion of the algorithm. In powerlog, the online phase will be run on multiple sites.

# Initialisation
The Clustream algorithm specifies that the initial micro-clusters are created by an offline process using a standard k-means clustering algorithm. The initialisation methods used for standard k-means clustering is usually the Forgy<sup>1</sup> method which randomly chooses one observation for each cluster that needs to be created. In powerlog the Clustream will assign a new cluster to each of the first <i>q</i> data items, where q is the maximum number of clusters that can ever exist.


***

[1] E.W. Forgy (1965). "Cluster analysis of multivariate data: efficiency versus interpretability of classifications". Biometrics 21: 768–769