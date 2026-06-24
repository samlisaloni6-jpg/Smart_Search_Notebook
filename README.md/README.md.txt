# Smart Search Notebook

Smart Search Notebook is an AI-powered notebook generation system that automatically searches multiple sources and creates structured notes, image references, and educational video resources for any topic.

The project is designed to help users quickly generate study notes, research summaries, or topic-based notebooks in PDF format.

---

## Features

* Smart topic-based information retrieval
* Multi-source search support

  * Wikipedia for structured knowledge
  * DuckDuckGo as fallback for broader web results
* Automatic note generation with proper headings
* Topic-related image reference links
* Educational YouTube video recommendations
* PDF notebook generation
* Works for:

  * General topics
  * Technical concepts
  * Historical topics
  * Places
  * Famous personalities

---

## Tech Stack

* Python
* Wikipedia API
* DuckDuckGo Search
* YouTube Search Python
* BeautifulSoup
* Requests
* ReportLab
* Google Colab

---

## Project Workflow

1. User enters any topic
2. System searches Wikipedia
3. If unavailable, falls back to DuckDuckGo search
4. Extracts and structures content into notes
5. Fetches related image links
6. Fetches educational YouTube videos
7. Generates a PDF notebook

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Smart-Search-Notebook.git
cd Smart-Search-Notebook
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Usage

Run the notebook in Google Colab or Jupyter Notebook.

Enter any topic such as:

* Rajasthan
* BERT
* Nikola Tesla
* Machine Learning
* Ancient Egypt

The system will generate:

* Structured notes
* Related image links
* Recommended YouTube videos
* Downloadable PDF notebook

---

## Example Output

Input:
BERT

Output:

* Introduction
* Architecture
* Applications
* Advantages
* Limitations
* Image references
* Educational videos
* Final PDF notebook

---

## Future Improvements

* Gemini API integration for better summarization
* Research paper retrieval from arXiv/IEEE
* Diagram generation
* Handwritten-style note formatting
* Streamlit web app deployment

---

## Author

Built as a Generative AI + Retrieval project for learning, portfolio, and practical knowledge generation.
