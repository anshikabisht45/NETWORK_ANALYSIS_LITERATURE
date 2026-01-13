Alright bestie, let’s do this **properly**—from *“I know what centrality means”* → *“I understand the math behind it and can explain it in exams / viva / projects”*.
I’ll teach + give **clean notes you can copy-paste**. No stress, we go step-by-step 🧠✨

---

# 📌 Network Analysis: Mathematics & Statistics Behind Centrality Measures

## 1️⃣ What is a Network (Graph) — mathematically?

A **network** is represented as a **graph**:

[
G = (V, E)
]

* ( V ) = set of **nodes** (vertices)
* ( E ) = set of **edges** (links)

### Types of graphs

* **Undirected**: edges have no direction
* **Directed**: edges have direction (A → B)
* **Weighted**: edges have weights (distance, cost, strength)
* **Unweighted**: all edges equal

### Mathematical representation

1. **Adjacency matrix** ( A )
   [
   A_{ij} =
   \begin{cases}
   1 & \text{if node } i \text{ is connected to } j \
   0 & \text{otherwise}
   \end{cases}
   ]

2. **Adjacency list** (list of neighbors per node)

---

## 2️⃣ Degree Centrality (the easiest one)

![Image](https://www.sci.unich.it/~francesc/teaching/network/img/indegree.png)

![Image](https://mathinsight.org/media/image/image/small_undirected_network_numbered.png)

![Image](https://www.researchgate.net/publication/333968671/figure/fig5/AS%3A11431281247847028%401716945084256/Basic-concept-of-network-centralities-A-Hubs-connector-or-provincial-refer-to-nodes.tif)

### 💡 Idea

“How many direct connections does a node have?”

### Mathematical definition

For node ( v ):

[
C_D(v) = \deg(v)
]

Where:

* ( \deg(v) ) = number of edges connected to node ( v )

### Normalized degree centrality

[
C_D^{norm}(v) = \frac{\deg(v)}{n - 1}
]

* ( n ) = total number of nodes
* Max possible degree = ( n-1 )

### For directed graphs

* **In-degree**: incoming edges
* **Out-degree**: outgoing edges

### 📊 Statistical intuition

* Local importance
* Sensitive to noise
* Does **not** capture global structure

---

## 3️⃣ Shortest Path — backbone of most centralities

Before closeness & betweenness, you **must** understand shortest paths.

### Shortest path distance

[
d(u, v) = \text{minimum number of edges from } u \text{ to } v
]

Algorithms used:

* **BFS** → unweighted graphs
* **Dijkstra** → weighted graphs
* **Floyd–Warshall** → all-pairs shortest paths

This distance matrix is what powers most centrality measures.

---

## 4️⃣ Closeness Centrality (global reach)

![Image](https://media.geeksforgeeks.org/wp-content/cdn-uploads/closeness-centrality.png)

![Image](https://graphable.ai/wp-content/uploads/2022/12/image-11-1024x594.png)

![Image](https://www.researchgate.net/publication/220346529/figure/fig1/AS%3A670025920819201%401536758036175/Average-shortest-path-length-and-the-number-of-nodes-According-to-the-definition-of.png)

### 💡 Idea

“How close is a node to **all other nodes**?”

### Mathematical definition

For node ( v ):

[
C_C(v) = \frac{1}{\sum_{u \neq v} d(v, u)}
]

Where:

* ( d(v,u) ) = shortest path distance

### Normalized version

[
C_C^{norm}(v) = \frac{n - 1}{\sum_{u \neq v} d(v, u)}
]

### ⚠️ Important edge case

If graph is **disconnected**, distances → infinity
Solution used in practice:

* Harmonic closeness:
  [
  C_H(v) = \sum_{u \neq v} \frac{1}{d(v,u)}
  ]

### 📊 Statistical meaning

* Measures **information spread efficiency**
* Related to **average path length**
* Nodes with high closeness = fast communicators

---

## 5️⃣ Betweenness Centrality (control & brokerage)

![Image](https://www.researchgate.net/publication/282990849/figure/fig1/AS%3A613858624426027%401523366709798/Example-Betweenness-Centrality-scores-for-a-small-graph.png)

![Image](https://www.researchgate.net/publication/313321211/figure/fig1/AS%3A460642034425856%401486837027562/Top-Graphical-illustration-of-betweenness-centrality-Betweenness-centrality-is-defined.png)

![Image](https://www.researchgate.net/publication/6380703/figure/fig5/AS%3A341864541638669%401458518266706/Schematic-Showing-a-Bottleneck-and-the-Four-Categories-of-Nodes-in-a-Network-Four-nodes.png)

### 💡 Idea

“How often does a node lie on shortest paths between others?”

### Mathematical definition

[
C_B(v) = \sum_{s \neq v \neq t}
\frac{\sigma_{st}(v)}{\sigma_{st}}
]

Where:

* ( \sigma_{st} ) = total shortest paths from ( s ) to ( t )
* ( \sigma_{st}(v) ) = shortest paths passing through ( v )

### Normalization (undirected)

[
C_B^{norm}(v) = \frac{2C_B(v)}{(n-1)(n-2)}
]

### 📊 Statistical intuition

* Captures **network control**
* High variance distribution
* Important for vulnerability analysis (remove this node → network breaks)

---

## 6️⃣ Eigenvector Centrality (importance by association)

![Image](https://media.geeksforgeeks.org/wp-content/uploads/EigenvectorCentrality.png)

![Image](https://towardsdatascience.com/wp-content/uploads/2020/08/1gdH6JmSIOf0JxtNWhN6yjg.png)

![Image](https://robertsweeneyblanco.github.io/Programming_for_Mathematical_Applications/_images/pageranks-example.png)

### 💡 Idea

“A node is important if it connects to **important nodes**.”

### Mathematical formulation

[
x_i = \frac{1}{\lambda} \sum_j A_{ij} x_j
]

In matrix form:
[
Ax = \lambda x
]

Where:

* ( A ) = adjacency matrix
* ( x ) = eigenvector
* ( \lambda ) = largest eigenvalue

### Key points

* Based on **linear algebra**
* Uses **spectral properties** of graph
* Requires connected graph

### 📊 Statistical meaning

* Recursive importance
* Basis of **PageRank**
* Sensitive to hubs

---

## 7️⃣ PageRank (probabilistic centrality)

### 💡 Idea

“What’s the probability a random walker lands on this node?”

### Formula

[
PR(v) = \frac{1-d}{N} + d \sum_{u \in N(v)} \frac{PR(u)}{L(u)}
]

Where:

* ( d ) = damping factor (~0.85)
* ( L(u) ) = outgoing links from node ( u )

### Statistical interpretation

* Markov chains
* Stationary distribution
* Random walk model

---

## 8️⃣ Network-level statistics (important!)

### Average path length

[
L = \frac{1}{n(n-1)} \sum_{i \neq j} d(i,j)
]

### Clustering coefficient

Local:
[
C_v = \frac{2E_v}{k_v(k_v-1)}
]

Global:
[
C = \frac{1}{n} \sum_v C_v
]

### Density

[
D = \frac{2|E|}{n(n-1)}
]

---

## 9️⃣ Statistical thinking behind network measures

| Concept     | Statistical idea            |
| ----------- | --------------------------- |
| Degree      | Frequency distribution      |
| Betweenness | Skewed / power-law          |
| Closeness   | Mean distance               |
| Eigenvector | Spectral dominance          |
| PageRank    | Probability & Markov chains |

Most real networks show:

* **Power-law degree distribution**
* Few hubs, many low-degree nodes
* Non-normal distributions → use medians, ranks

---

# viva

Alright, viva mode ON 😌🧠
Below are **exam + viva–ready questions with crisp but smart answers**.
You can literally **memorize / copy-paste** these. I’ll keep the language teacher-approved but not boring.

---

# 📌 Network Analysis: Viva Questions with Answers

## 1️⃣ What do you mean by a network in mathematical terms?

**Answer:**
A network is mathematically represented as a **graph** ( G = (V, E) ), where

* ( V ) is the set of nodes (vertices)
* ( E ) is the set of edges (connections between nodes)

Graphs can be directed or undirected, weighted or unweighted, depending on whether edges have direction or weights.

---

## 2️⃣ What is centrality in network analysis?

**Answer:**
Centrality is a quantitative measure used to determine the **importance or influence of a node** within a network, based on its position, connectivity, or role in information flow.

---

## 3️⃣ What is Degree Centrality and how is it calculated?

**Answer:**
Degree centrality measures the **number of direct connections** a node has.

Mathematically:
[
C_D(v) = \deg(v)
]

Normalized degree centrality:
[
C_D^{norm}(v) = \frac{\deg(v)}{n - 1}
]

It reflects **local importance** only.

---

## 4️⃣ What is the difference between degree and normalized degree centrality?

**Answer:**

* Degree centrality gives the **raw number of connections**
* Normalized degree centrality scales the value between 0 and 1, allowing **comparison across networks of different sizes**

---

## 5️⃣ What is shortest path and why is it important?

**Answer:**
The shortest path is the **minimum number of edges (or minimum cost)** required to travel between two nodes.
It is important because **closeness and betweenness centrality are entirely based on shortest path calculations**.

---

## 6️⃣ Define Closeness Centrality mathematically.

**Answer:**
Closeness centrality measures how close a node is to all other nodes in the network.

[
C_C(v) = \frac{1}{\sum_{u \neq v} d(v,u)}
]

Normalized form:
[
C_C^{norm}(v) = \frac{n - 1}{\sum_{u \neq v} d(v,u)}
]

Nodes with high closeness can **spread information efficiently**.

---

## 7️⃣ What happens to closeness centrality in disconnected graphs?

**Answer:**
In disconnected graphs, distances between some nodes become infinite, making closeness undefined.
To solve this, **harmonic closeness centrality** is used:

[
C_H(v) = \sum_{u \neq v} \frac{1}{d(v,u)}
]

---

## 8️⃣ What is Betweenness Centrality?

**Answer:**
Betweenness centrality measures how often a node lies on the **shortest paths between other node pairs**, indicating control over information flow.

[
C_B(v) = \sum_{s \neq v \neq t}
\frac{\sigma_{st}(v)}{\sigma_{st}}
]

---

## 9️⃣ What does a high betweenness centrality indicate?

**Answer:**
A high betweenness centrality indicates that the node acts as a **bridge or bottleneck**, controlling communication between different parts of the network.

---

## 🔟 Why is betweenness centrality computationally expensive?

**Answer:**
Because it requires computing **shortest paths between all pairs of nodes**, which has high time complexity, especially for large networks.

---

## 1️⃣1️⃣ What is Eigenvector Centrality?

**Answer:**
Eigenvector centrality measures a node’s importance based on the idea that **connections to important nodes contribute more than connections to less important nodes**.

[
Ax = \lambda x
]

It is derived from the **principal eigenvector** of the adjacency matrix.

---

## 1️⃣2️⃣ How is eigenvector centrality different from degree centrality?

**Answer:**

* Degree centrality counts connections
* Eigenvector centrality weighs **who you are connected to**

A node with fewer but highly influential neighbors may have a higher eigenvector score.

---

## 1️⃣3️⃣ What statistical concept is behind eigenvector centrality?

**Answer:**
Eigenvector centrality is based on **linear algebra and spectral analysis**, specifically eigenvalues and eigenvectors of the adjacency matrix.

---

## 1️⃣4️⃣ What is PageRank and how is it related to eigenvector centrality?

**Answer:**
PageRank is a variant of eigenvector centrality that models a **random walk with probability**.

It uses:

* Markov chains
* Probability distributions
* A damping factor to avoid dead ends

---

## 1️⃣5️⃣ What is the damping factor in PageRank?

**Answer:**
The damping factor (usually 0.85) represents the probability that a random walker **continues following links instead of jumping randomly** to another node.

---

## 1️⃣6️⃣ What is network density?

**Answer:**
Network density measures how many edges exist compared to the maximum possible number of edges.

[
D = \frac{2|E|}{n(n-1)}
]

It reflects how **sparse or dense** a network is.

---

## 1️⃣7️⃣ What is the clustering coefficient?

**Answer:**
The clustering coefficient measures the tendency of a node’s neighbors to be **connected among themselves**, indicating local cohesiveness.

---

## 1️⃣8️⃣ Why are network centrality distributions often not normal?

**Answer:**
Most real-world networks follow a **power-law distribution**, where:

* Few nodes act as hubs
* Most nodes have low connectivity

This leads to skewed, non-normal distributions.

---

## 1️⃣9️⃣ Which centrality is best for identifying influential spreaders?

**Answer:**

* **Degree** → fast local spread
* **Closeness** → fast global spread
* **Betweenness** → control points
* **Eigenvector/PageRank** → long-term influence

The choice depends on the **research question**.

---

## 2️⃣0️⃣ Give a biological example of centrality.

**Answer:**
In protein–protein interaction networks:

* High-degree proteins often represent **essential proteins**
* High-betweenness proteins act as **signaling bridges**
* High-eigenvector proteins interact with other key regulatory proteins

---------

