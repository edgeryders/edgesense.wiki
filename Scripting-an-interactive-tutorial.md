Intro:

Welcome to the Edgesense interactive tutorial. Imagine you are a moderator of this community (maybe you are!). We will ask you five questions, each addressing a concrete problem that you, as administrator, might have. Below the question you will find a hint, that contains information about how to use the EdgeSense interface to answer the question. The tutorial's purpose is to learn how to interpret social network analytics. 

After each question we ask you to rate the usefulness of the features you have been using. The data from the survey are recorded in anonymous form, and we only use them to improve Edgesense.


Each tutorial step employs a **question** Q, encoding a concrete problem that the community manager might have; a **hint** H, that contains information about how to use the EdgeSense interface to answer the question; and and **answer** A, that gives the user feedback.

Q1. Look at your community's network of relationship and click on a *highly central* node. The more central the better!

H1. Click on the lock to zoom and move the network; hover over nodes to discover their degree and centrality metrics. Click on the ? icon to learn more about the meaning of these metrics.

<on click: read node's betweenness centrality and compute the centrality "bin" it is in. Not decile, because people will not click on a very low centrality node. Bins might be: 
* node is among the 50% least central nodes
* node is among the 50% most central nodes
* node is among the 25% most central nodes
* node is among the 10% most central nodes
* node is among the 5% most central nodes
* node is among the 1% most central nodes>

A1. You have selected [username]. It is one of the X% most central nodes of this network. Try again?

(upon clicking "Next"):

S.1 As you have seen, Edgesense lets you discover how central each individual user is in the conversation. How useful do you think this is?

AS [very useful XOR somewhat useful XOR useless]

Q2. What percentage of all relationships occurring on your community do you think involve moderators? (Relationships, represented by an edge in the graph, occur when a user comments another user.)

H2. Check/uncheck the "Moderators?" box to show/hide moderators and all edges incident to them. 

<multiple choice: 
* less than 20%
* between 20 and 40%
* between 40 and 60%
* between 60 and 80%
* more than 80%
compute true value, then>

A2. (Well done! if right) Moderators in this network account for X% of all relationships.

(upon clicking "Next"):

S2 As you have seen, Edgesense lets you investigate the role of moderators in the conversation. How useful do you think this is?

AS [very useful XOR somewhat useful XOR useless]

Q3. In the latest period for which we have data, how self-sustaining is your community (excluding the contribution of moderators? Consider only posts, not comments, in your answer. 

In the latest period, users in your community, moderators excluded, have contributed
* less than 20% of all posts
* between 20 and 40% of all posts
* between 40 and 60% of all posts
* between 60 and 80% of all posts
* more than 80% of all posts

H3. Look below the graph for the three line charts; click on the ? icon of each of them to learn more about their meaning. 

<compute share of posts written by the community in the final period>

A3. (Well done!) Your non-moderator community members have contributed X% of posts.

(upon clicking "Next"):

S3 As you have seen, Edgesense lets you measure how much moderators contribute to your community's activity. How useful do you think this is?

AS [very useful XOR somewhat useful XOR useless]

Q4. Over the last 5 periods, has the share of comments written by non-moderators increased or decreased?

* It has increased: the conversation has become more sustainable
* It has decreased: the conversation has become more sustainable
* It has increased: the conversation has become less sustainable
* It has decreased: the conversation has become less sustainable

H4. The three line charts at the bottom of the page are divided into 20 datapoints (?). Look at what happened over the rightmost 5. Is the line representing the share of comments going up or down? Click on the ? icon on the chart to learn more about its interpretation.

A4. 
* (Well done)! The share of comments written by non-moderators has increased. This means that the conversation has become more self-sustaining lately. Good work!
* or (Well done)! The share of comments written by non-moderators has decreased. This means that the conversation has become less self-sustaining lately. Is it a random fluctuation or a trend? Do you have a plan to fix it? 
* or The share of comments written by non-moderators has indeed increased. However, if anything this means that the conversation might have become more self-sustaining lately, not less. Good work!
* or The share of comments written by non-moderators has indeed decreased. However, if anything this means that the conversation might have become less self-sustaining lately, not more. Is it a random fluctuation or a trend? Do you have a plan to fix it? 

(upon clicking "Next"):

S4 As you have seen, Edgesense lets you discover how central each individual user is in the conversation. How useful do you think this is?

AS [very useful XOR somewhat useful XOR useless]

Q5. Network modularity is higher when a network can be divided quite naturally into subcommunities of nodes that are more connected to other nodes in the same subcommunity than to nodes in other subcommunities. Does the presence of moderators increase or decrease modularity in your network?

* Moderators increase modularity, because they talk mostly to each other
* Moderators increase modularity, because they tend to talk with very many different people in the network.
* Moderators reduce modularity, because they talk mostly to each other
* Moderators reduce modularity, because they tend to talk with very many different people in the network.

H5. Check/uncheck the "Moderators?" box to show/hide moderators, and look at what happens to the modularity network.

<compare modularity with moderators and without>

A5. 
* (Well done!) Your moderators do indeed increase modularity. This may indeed signal that they are talking mostly to each other, or to a small group of people in the community
* or (Well done!) Your moderators do indeed decrease modularity. This may happen because moderators try to engage many or most new users, and so they end up acting as hubs, pulling the whole network together. 
A5. In your network 

(upon clicking "Next"):

S5. As you have seen, Edgesense lets you discover and explore the subcommunities emerging from the conversation. How useful do you think this is?

AS. [very useful XOR somewhat useful XOR useless]

Finale:

S6. You have gotten X answers out of 5 right. Congratulations, and thank you for using this tutorial.

Please leave a message to the Edgesense development team. It could be feedback, request for more features, or just saying hi. You can write in any language, we'll manage.

* free text block goes here *