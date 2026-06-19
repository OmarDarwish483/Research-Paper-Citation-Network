# 🔍 Research Paper Citation Network Analyzer

**Uncover the academic influence of any research paper by visualizing its citation network in an interactive graph!**

This Jupyter Notebook leverages the **Google Scholar API** to fetch citation data for a given research paper and constructs a **directed citation network** using **NetworkX** and **Matplotlib**. The result is a stunning visualization that reveals how a paper has shaped subsequent research.

---

## 📖 Overview

### **Goal**
Build an automated tool to:
- Fetch the most relevant research paper for a given search term (e.g., "Ahmed Zewail").
- Retrieve all papers that cite the main paper.
- Visualize the citation relationships as a **directed graph**, where nodes represent papers and edges represent citations.

### **Problem Solved**
Academic researchers, students, and data scientists often need to:
- Understand the **impact** of a research paper.
- Identify **key follow-up works** in a field.
- Explore **research trends** through citation patterns.

This notebook automates the tedious process of manually searching for citations and provides an **intuitive, visual summary** of a paper’s influence.

### **Approach**
1. **API Integration**: Uses the **SerpAPI Google Scholar engine** to fetch search results and citation data.
2. **Graph Construction**: Builds a **directed graph** where:
   - The **main paper** is the central node (highlighted in gold).
   - **Citing papers** are connected via directed edges.
   - Node size reflects **citation count** (larger = more influential).
   - Node color differentiates papers for clarity.
3. **Visualization**: Renders the network using **NetworkX** and **Matplotlib** with a **spring layout** for optimal readability.

---

## 🗂️ Notebook Structure

| **Code Cell** | **Description** |
|--------------|----------------|
| **1-3** | Installs required Python packages (`google-serp-api`, `serpapi`, `google-search-results`). |
| **4** | Imports libraries (`serpapi`, `networkx`, `matplotlib`) and sets up the **Google Scholar API key**. Takes user input for the research paper search term. |
| **5** | Fetches the **top search result** (main paper) and extracts its title and citation ID. |
| **6** | Retrieves all papers that **cite the main paper** and prints their titles + publication summaries. |
| **7** | Constructs a **directed citation graph** and visualizes it with:
   - **Custom node sizes** (based on citation count).
   - **Color-coded nodes** (main paper in gold, others in a 20-color palette).
   - **Truncated labels** (showing paper title + first 80 chars of summary).
   - **Spring layout** for optimal spacing. |

---

## 🔬 Key Techniques & Libraries

| **Category**       | **Libraries / Methods** | **Purpose** |
|--------------------|------------------------|-------------|
| **API Integration** | `serpapi`, `GoogleScholarSearch` | Fetches Google Scholar search results and citation data. |
| **Data Processing** | Python `dict`, list comprehensions | Extracts and structures citation metadata. |
| **Graph Theory** | `networkx` (`DiGraph`, `spring_layout`) | Constructs and layouts the citation network. |
| **Visualization** | `matplotlib`, `get_cmap` | Renders the graph with custom styling (colors, sizes, labels). |
| **Error Handling** | `try-except` blocks | Gracefully handles API errors. |

---

## 🚀 How to Run

### **Prerequisites**
- Python 3.7+
- Jupyter Notebook / JupyterLab
- A **SerpAPI key** (free tier available at [serpapi.com](https://serpapi.com/))

### **Step-by-Step Instructions**

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your-username/research-citation-network.git
   cd research-citation-network
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   *If `requirements.txt` is not provided, install manually:*
   ```bash
   pip install google-serp-api serpapi networkx matplotlib jupyter
   ```

3. **Set Up API Key**
   - Replace the placeholder API key in **Code Cell 4** with your own SerpAPI key:
     ```python
     API_KEY = "your_serpapi_key_here"
     ```

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook PROJECT.ipynb
   ```

5. **Run the Notebook**
   - Execute all cells sequentially.
   - When prompted, enter a **research paper search term** (e.g., "Ahmed Zewail" or "Deep Learning").

6. **View the Output**
   - The final cell will display the **citation network graph** (see example below).

---

## 📊 Results / Insights

### **Example Output**
When searching for **"Ahmed Zewail"** (Nobel Prize-winning chemist), the notebook generates a citation network like this:

![Citation Network for "Ahmed Zewail"](visualization_1.png)
**Figure 1**: *Citation network for the paper "Femtochemistry: Atomic-Scale Dynamics of the Chemical Bond Using Ultrafast Lasers". The central gold node represents the main paper, while surrounding nodes are citing works. Node size correlates with the citing paper's own citation count.*

### **Key Observations**
1. **Central Influence**: The main paper (gold node) is the most connected, indicating its **high impact** in the field.
2. **Citation Clusters**: Groups of similarly colored nodes may represent **sub-fields** or **collaborative research efforts**.
3. **Outliers**: Smaller, isolated nodes could be **recent papers** with fewer citations or **niche applications**.
4. **Publication Trends**: The **summary snippets** in node labels reveal common themes (e.g., "ultrafast spectroscopy," "molecular dynamics").

---

## 💡 Possible Extensions

| **Idea** | **Implementation Details** |
|----------|---------------------------|
| **Interactive Graph** | Replace `matplotlib` with `Plotly` or `PyVis` for **zoomable, clickable** networks. |
| **Temporal Analysis** | Add a **time slider** to show how the citation network evolves over years. |
| **Co-Authorship Network** | Extend the graph to include **author collaborations** alongside citations. |
| **Keyword Extraction** | Use **NLP (spaCy, NLTK)** to extract and visualize **key topics** from paper abstracts. |
| **Citation Metrics** | Calculate **h-index**, **PageRank**, or **betweenness centrality** for nodes. |
| **Export Options** | Add buttons to export the graph as **PNG, SVG, or GEXF** (for Gephi). |
| **Multi-Paper Search** | Allow users to input **multiple papers** and compare their citation networks. |
| **Automated Reports** | Generate a **PDF/HTML report** with network stats and insights. |

---

## 📊 Contributors

### Omar Hany Darwish

- **GitHub**: [OmarHanyDarwish](https://github.com/OmarDarwish483)
- **LinkedIn**: [Omar Hany Darwish](https://www.linkedin.com/in/omardrwish/)
- **Email**: darwishomar158@gmail.com