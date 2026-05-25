# Discovering Circles of Friends in Social Networks

This repository contains the code and documentation for a Social Network Analysis (SNA) project focused on identifying "circles of friends" within Twitter social networks. The study utilizes graph-theoretic metrics and machine learning clustering algorithms to understand network structures and user influence.

## Project Overview

In the digital age, understanding the formation of closely connected groups within large social networks is crucial for identifying social dynamics and fostering engagement. This project applies NetworkX for structural analysis and Scikit-Learn for identifying user clusters based on interaction patterns and shared interests.

### Key Objectives
- Conduct exploratory network analysis using **NetworkX**, **Matplotlib**, and **Seaborn**.
- Implement and compare **K-Means** and **DBSCAN** clustering algorithms for circle discovery.
- Evaluate clustering quality using **Silhouette Scores** and **Inertia**.
- Analyze cluster features to identify influential nodes and niche communities.

## Technical Stack

- **Graph Analysis:** [NetworkX](https://networkx.org/)
- **Machine Learning:** [Scikit-Learn](https://scikit-learn.org/) (K-Means, DBSCAN, PCA)
- **Data Processing:** Pandas, NumPy, JSON
- **Visualization:** Matplotlib, Seaborn
- **Environment:** Conda (`econ` environment)

## Methodology

The research methodology follows a structured pipeline from data curation to advanced network modeling and clustering.

### 1. Data Collection & Curation
- **Source:** Kaggle "Twitter Friends" dataset (Hubert Wassner).
- **Scope:** 40,000 active Twitter users participating in trending topics.
- **Filtering:** Minimum threshold of 100 followers and 100 followings to exclude spam and inactive profiles.
- **Key Variables:**
  - `id`: Constant unique numerical identifier.
  - `followerCount` / `friendsCount`: Popularity and engagement metrics.
  - `friends`: Adjacency list of followed user IDs.
  - `tags`: Hashtags used, reflecting user interests.
  - `lastSeen` / `tweetID`: Temporal activity tracking.

### 2. Data Preprocessing & Feature Engineering
- **Network Sampling:** To manage computational complexity, visualizations are performed on a randomly sampled subgraph of 5,000 nodes.
- **Categorical Encoding:** The `tags` column was transformed using `MultiLabelBinarizer`, resulting in a binary matrix of 131 interest-based features.
- **Influence Ratio:** Engineered a new metric—`followerCount / friendsCount`—to distinguish between influencers (high ratio) and socially engaged users (low ratio).
- **Standardization:** Numerical features were normalized using **Standard Scaling** (Z-score normalization) to ensure balanced influence during clustering.
- **Dimensionality Reduction:** Applied **PCA** to reduce the 131-feature space to 4-5 principal components, capturing ~90% of the total variance while enabling efficient 2D visualization.

### 3. Network Analysis (Graph Theory)
- **Structural Distribution:** Analysis of degree distribution to identify network "hubs" vs. peripheral nodes.
- **Centrality Measures:** 
  - **Betweenness Centrality:** Identifying "bridge" nodes that control information flow.
  - **Closeness Centrality:** Measuring the "reach" of nodes within the network.
- **Connectivity:** Evaluation of connected components to identify the primary network structure and isolated sub-communities.
- **Assortativity Analysis:** Computed based on follower counts, yielding a negative coefficient (-0.352), indicating heterophily (influential users connecting with less followed users).
- **Clustering Metrics:** Calculation of Global/Local Clustering Coefficients and Graph Density to assess network integration.

### 4. Machine Learning Clustering
- **Community Detection:** Implementation of the **Louvain Method** and **Greedy Modularity Optimization** for structural partitioning.
- **K-Means Clustering:**
  - Optimized using the **Elbow Method** and **Silhouette Analysis**.
  - Identified 4 distinct user clusters based on behavioral and interest-based features.
- **DBSCAN (Density-Based Clustering):**
  - Parameters tuned using **k-Nearest Neighbors (k-NN)** distance graphs.
  - Optimal $\epsilon$ determined by identifying the "knee" point in the distance to the 5th nearest neighbor.
  - Effectively distinguished between core dense regions and peripheral noise (outliers).

## Key Results

- **Clustering Performance:** K-Means significantly outperformed DBSCAN with a **Silhouette Score of 0.96** compared to 0.80.
- **Network Structure:** Identified a highly interconnected core surrounded by peripheral, more isolated groups.
- **Influencer Identification:** Successfully isolated a cluster of high-influence users (mean >4.9M followers).
- **Topic Analysis:** Shared interests (e.g., `#nationaldogday`, `#backtohogwarts`) were used to characterize distinct user groups.

## Directory Structure

- `Data/`: Raw `data.csv` and primary Jupyter notebooks.
- `Data/images/`: Visualizations of network metrics and clustering results.
- `Main/`: Report drafts and auto-recovered documents.
- `Root/`: Final dissertation (`final SNA.docx`) and project planning files.

## Usage

### Prerequisites
- Python 3.x
- Conda

### Setup
Activate the pre-configured environment:
```bash
conda activate econ
```

### Running the Analysis
The main workflow is contained within:
`Data/data_analysis_main.ipynb`

## References
- Al-Taie, M. Z., & Kadry, S. (2017). *Python for Graph and Network Analysis*. Springer.
- Wassner, H. "Twitter friends" dataset on Kaggle.

---
*September 2024*
