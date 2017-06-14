# CS5560 Knowledge Discovery and Management 

### Name: Sreelakshmi Nandanamudi
### Classid:17

We are supposed to build a knowledge graph for the following input (text data).

### _1.Describe your knowledge about knowledge graph._

The Knowledge Graph is a knowledge base used by Google to enhance its search engine's search results with semantic-search information gathered from a wide variety of sources. Knowledge Graph display was added to Google's search engine in 2012, starting in the United States, having been announced on May 16, 2012.[1] It provides structured and detailed information about the topic in addition to a list of links to other sites. The goal is that users would be able to use this information to resolve their query without having to navigate to other sites and assemble the information themselves.

_Here are a few important tips to get into the system and leverage the Knowledge Graph for our own benefits._

1. Optimize Content As You Normally Do
2. Use Schema Markups Whenever Possible
3. Encourage Customer Reviews and Testimonials
4. Answer Specific “How-to” Questions
5. Step-by-Step Instructional Guides
6. Write Better Headlines and Increase the CTR

**_The Knowledge Graph enhances Google Search in three main ways to start:_**

### 1. Find the right thing
Language can be ambiguous—do you mean Taj Mahal the monument, or Taj Mahal the musician? Now Google understands the difference, and can narrow your search results just to the one you mean.

### 2. Get the best summary
With the Knowledge Graph, Google can better understand your query, so we can summarize relevant content around that topic, including key facts you’re likely to need for that particular thing. For example, if you’re looking for Marie Curie, you’ll see when she was born and died, but you’ll also get details on her education and scientific discoveries.

### 3. Go deeper and broader
Finally, the part that’s the most fun of all—the Knowledge Graph can help you make some unexpected discoveries. You might learn a new fact or new connection that prompts a whole new line of inquiry. 

### _2. Why do we want to build such a knowledge graph?_

To build a knowledge graph, you must first answer two questions required to build any graph:

What are the nodes? In a knowledge graph, they will be related to semantic concepts such as persons, entities, events etc.
What are the edges? They will be defined by relationships between nodes based on semantics.

There are several possibilities, which are not exclusive, and in fact largely complementary:

Reputable open semantic database such as Wikipedia or Freebase

General web content of higher quality such as newspaper and other article archives

Open crawl database

Crawling yourself

### _3.What steps are required?_

The following diagram shows the steps for constructing knowledge graph
Step1: Perform NLP operations on the text

Step2: Information Retrieval/Information Extraction

Step 3: Topic Discovery

Step 4: Knowledge Graph Construction

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiPS-ICE/blob/master/KDM-ICE-1/ICE-1A/steps.PNG)

### _4.What are the challenges?_
Creating a large knowledge base is actually quite a challenge in part due to the difficulties and subtleties of language and the ethereal transient nature of knowing something (e.g. facts and knowledge are continuously evolving).

### Constructing a knowledge graph involves several challenges.
First, when consolidating the data from various data sources, we hadto align the data across available sources.

Second, given the size of the data sources we had to develop a scalable approach that could link the data across sources with millions of entities.

Finally, since the web is subject to a constant growth, we designed an approach that makes it easy to include new sources by extending an existing knowledge graph with the data of any new data sources that become available.