# Project 3 – Keyword Co-occurrence Network Analysis Report

## 1. Data Preparation and Network Construction

During the initial dataset exploration, I found 11 missing titles, abnormal titles such as "Feb/03", and different numbers of keywords across articles. To prepare the data for further analysis, I handled titles and keywords separately. For the titles, I removed all the rows with missing or abnormal titles. For the keywords, I created a list for each article to store its non-missing keywords and converted all keywords to lowercase.

After processing the data, I constructed a symmetric adjacency matrix using unique keywords extracted from all the articles. Most entries in the matrix are zero, indicating that most keyword pairs do not appear together. The matrix was then converted into an undirected weighted network containing **248 nodes and 2,141 edges**. This shows that many keywords are connected, but not all possible keyword pairs appear together.

## 2. Degree and Strength Analysis

To better understand keyword importance, I calculated the degree and strength of each node. For example, equity has a degree and strength of 10, meaning that each of its connections has a weight of one. In contrast, organizational sociology has a degree of 66 and a strength of 96, which means that it is connected to 66 different keywords, and some of these keyword pairs co-occur more than once.

When comparing the top 10 keywords by degree and strength, I found that both lists contain the same ten keywords. **Organizational behavior ranks first in both degree (166) and strength (265)**, suggesting that it is the most central topic in the network. However, the rankings differ in the seventh, eighth, and tenth positions. For example, strategic planning has a higher degree but a lower strength than corporate governance. This indicates that strategic planning is connected to a wider range of keywords, but its co-occurrence frequency per connection is lower on average. This ranking difference shows that having more connections does not necessarily mean having a higher total co-occurrence weight.

## 3. Keyword Co-occurrence Analysis

Among the top 10 keyword pairs, **organizational effectiveness and organizational behavior have the highest edge weight (11)**, indicating that these two keywords frequently appear together in scientific publications and suggesting a strong association between them. Moreover, organizational behavior appears in eight of the ten pairs, further supporting its central role in the network.

## 4. Relationship Between Degree and Strength

The scatter plot shows a clear positive relationship between degree and strength. Keywords connected to a larger number of distinct keywords generally have higher total co-occurrence weights. This finding is consistent with the similarity between the two top-10 rankings by degree and strength.

## 5. Conclusion

Overall, organizational behavior is the most central keyword in the network, with the highest degree and strength, and it is closely associated with organizational effectiveness. The results also show a positive relationship between degree and strength, although more connections do not necessarily mean more frequent co-occurrences overall. Therefore, considering both degree and strength provides a more complete understanding of keyword importance and relationships between research topics.