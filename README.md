# SlidesGen

**SlidesGen** is a project that helps convert research papers and PDF documents into structured PowerPoint presentations. It extracts useful information from the document, generates summaries and keywords, and uses image search to make the presentation more informative and visually appealing.

## 📌 Project Overview

Creating presentations from lengthy research papers can take a lot of time. SlidesGen aims to simplify this process by automatically processing a PDF and generating presentation content from it.


## ✨ Features

* Upload and process PDF documents
* Extract text from PDF files
* Generate summaries from the extracted content
* Extract important keywords
* Search for relevant images
* Download images for use in presentations
* Generate PowerPoint presentations automatically
* Create structured slides from the processed document

## 🛠️ Technologies Used

* **Python**
* **Streamlit** – User interface
* **python-pptx** – PowerPoint generation
* **pdfplumber / pdfminer.six** – PDF text extraction
* **Transformers (BART)** – Text summarization
* **Sentence Transformers** – Text embeddings
* **KeyBERT** – Keyword extraction
* **Scikit-learn** – TF-IDF and text processing
* **LlamaIndex** – Document processing
* **Google Gemini Embeddings** – Embedding generation
* **DuckDuckGo / Unsplash / Google Custom Search** – Image search
* **python-dotenv** – Environment variable management

## ⚙️ How It Works

The basic workflow of SlidesGen is:

```text
PDF / Research Paper
        ↓
   Text Extraction
        ↓
   Text Processing
        ↓
 Summary & Keyword Extraction
        ↓
     Image Search
        ↓
   Slide Generation
        ↓
   PowerPoint (.pptx)
```

## 🔍 Image Search

SlidesGen includes an image-search module that can use multiple sources:

1. **DuckDuckGo** – does not require an API key
2. **Unsplash API** – requires an API key
3. **Google Custom Search API** – requires an API key and Search Engine ID

The image search module tries the available sources in sequence and uses the next source if a previous source does not return suitable results.
## 🚀 Getting Started
### 1. Clone the repository
```bash
git clone https://github.com/YOUR-USERNAME/Slideschain.git
cd Slideschain
```
Replace `YOUR-USERNAME` with your GitHub username.
### 2. Install dependencies

```bash
pip install -r requirements.txt
```

If a `requirements.txt` file is not available, install the required packages manually according to the project files.

### 3. Create the `.env` file

Create a `.env` file in the project root and add the required API credentials.

Example:

```env
UNSPLASH_API_KEY=your_unsplash_access_key
GOOGLE_API_KEY=your_google_api_key
GOOGLE_CX=your_google_custom_search_engine_id
```

**Important:** Never upload your actual API keys or `.env` file to GitHub.

### 4. Run the application

If the main Streamlit file is `app.py`, run:

```bash
streamlit run app.py
```

If your project uses a different main Python file, replace `app.py` with the appropriate filename.

## 📂 Project Structure

The project is organized into different modules for document processing, text processing, image search, and presentation generation.

```text
Slideschain/
│
├── app.py
├── requirements.txt
├── .gitignore
├── README.md
│
├── ... other project files
│
└── ...
```


## 👩‍💻 My Contribution

This was developed as a **group project during our B.Tech final year**.

My contribution included working on the project development, implementation, testing, and integration of the different modules used in SlidesGen.


## 🔮 Future Improvements

Some possible improvements include:

* Improving the quality of automatically generated slides
* Adding more image-search sources
* Improving the visual design of generated presentations
* Supporting additional document formats
* Adding more customization options for presentation templates
* Improving summarization for longer research papers
