There are three main stages to EdgeSense.
1. Drupal runs a database query and saves the results as JSON files. This is done through [Views Datasource](https://drupal.org/project/views_datasource). 
2. These JSON files are crunched to build the network and compute network analytics. This is performed by a Python script using the [NetworkX](http://networkx.github.io/) library. The script builds and computes a network for each week of life of the community. The computed networks are saved as a new set of JSON files. This is done asynchronously as a cron job.
3. Upon loading the page, a JavaScript script displays the result. A force layout algorithm (Force Atlas 2) is applied to the network for visualization purposes. 

In our [demo](http://wikitalia.github.io/edgesense/demo/) (1,200 users, 500 posts, 4,200 comments, 260 network nodes, 1600 network edges), step 2 takes about 90 seconds to compute; step 3 takes about 10 seconds on a good machine. 