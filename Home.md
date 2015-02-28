Reviewify Analytics Engine Pipeline

https://docs.google.com/drawings/d/1LBlxjoiTpVdi2AJoAJbvMP9wVu0uOP2CxMh_UpKYfiE

Welcome to the reviewify wiki!

Here we can do brainstorm and organize some of our thoughts.

The parser component is actually the analytics engine of this project, it involves data parsing, text mining, and statistics modeling. 

Couple good research articles for us to start:

1. Mining and Summarizing Customer Reviews 
   http://www.cs.uic.edu/~liub/publications/kdd04-revSummary.pdf

2. Detection and SummarizationofGenuineReviewusingVisual DataMining
   http://research.ijcaonline.org/volume43/number11/pxc3878522.pdf

3. Feature-based Customer Review Mining
   http://nlp.stanford.edu/courses/cs224n/2007/fp/johnnyw-hengren.pdf

4. Data Mining Product Reviews
   http://cacm.acm.org/blogs/blog-cacm/153962-data-mining-product-reviews/fulltext

5. Mining product opinions and reviews
http://www.slideshare.net/felipemattosinho/mining-product-opinions-and-reviews-on-the-web?related=1

Based on the above articles, the consumer reviews data mining normally involves those steps:

1. feature extraction

2. POS analysis

3. sentimental analysis

4. overall rating score

So far the pros and cons array we have in parse is on the right track. However we have few open questions:

1. what is the best way to do feature extraction and sentimental analysis? 
  In data mining no approach is perfect. So I expect a mixture approach backed by certain manual intervention. The approach may also be tailored to different data sources such as reviews from ebay vs bestbuy. 

2. should we do analysis offline or online?
  The current analysis can be done offline. We can scan through each sku in bestbuy or asin in amazon, and  store result in DB. I feel it could be our ultimate approach. 

3. which data sources should we use?
  Right now I start with bestbuy.com data, but we can expand to ebay, amazon and etc once we know how to crawl the sites.
  
