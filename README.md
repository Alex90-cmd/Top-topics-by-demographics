<h1>Blog Topic Analysis by Demographics (Python)</h1>

<p>
This project analyzes a large-scale blog dataset to identify the 
<strong>two most popular topics</strong> discussed across different demographic groups.
</p>

<h2>📊 Dataset</h2>
<p>
The dataset (sourced from Kaggle) consists of <strong>19,320 XML-formatted blog files</strong> 
collected from an anonymous blogging platform.
</p>

<ul>
<li>Each file contains blog posts from a single author</li>
<li>Metadata (e.g., gender, age, occupation) is embedded in the filename</li>
<li>Blog entries range approximately between <strong>2001–2004</strong></li>
</ul>

<h2>🎯 Objective</h2>
<p>Identify the <strong>top 2 most popular topics</strong> for the following demographic groups:</p>

<ul>
<li>Males</li>
<li>Females</li>
<li>Age ≤ 20</li>
<li>Age &gt; 20</li>
<li>Students</li>
<li>All users (overall baseline)</li>
</ul>

<h2>⚙️ Project Structure</h2>

<h3>script-for-segmentation.ipynb</h3>
<ul>
<li>Reads raw XML files</li>
<li>Extracts metadata from filenames</li>
<li>Segments data into required demographic groups</li>
</ul>

<h3>all_strategies_and_their_tfidfs.ipynb</h3>

<h4>Data Preprocessing</h4>
<ul>
<li>Convert text to lowercase</li>
<li>Remove non-essential special characters</li>
<li>Tokenization (word-level splitting)</li>
<li>POS tagging (focus on nouns, subjects, direct objects)</li>
<li>Stemming / Lemmatization</li>
</ul>

<h4>Feature Engineering</h4>
<ul>
<li>TF-IDF vectorization</li>
<li>Word frequency extraction based on:
  <ul>
    <li>Nouns only</li>
    <li>Subjects + direct objects</li>
  </ul>
</li>
</ul>

<h4>Topic Modeling</h4>
<ul>
<li>LDA (Latent Dirichlet Allocation) applied per demographic segment</li>
<li>Extraction of dominant topics per group</li>
</ul>

<h4>Final Output</h4>
<ul>
<li>Manual interpretation of model outputs</li>
<li>Identification of the <strong>top 2 topics per demographic</strong></li>
</ul>

<h2>🧠 Methodology</h2>
<p>
The project combines linguistic filtering, statistical weighting, and probabilistic modeling:
</p>

<ul>
<li>POS tagging</li>
<li>TF-IDF weighting</li>
<li>LDA topic modeling</li>
</ul>

<p>
This hybrid approach improves topic interpretability compared to raw frequency analysis.
</p>

<h2>📦 Technologies Used</h2>
<ul>
<li>Python</li>
<li>Jupyter Notebook (.ipynb)</li>
<li>NLP libraries (e.g., NLTK / spaCy)</li>
<li>Scikit-learn (TF-IDF, LDA)</li>
</ul>

<h2>🚀 How to Run</h2>
<ol>
<li>Download the dataset and place it in the project directory</li>
<li>Run notebooks in order:
  <ul>
    <li>script-for-segmentation.ipynb</li>
    <li>all_strategies_and_their_tfidfs.ipynb</li>
  </ul>
</li>
<li>Review outputs and extracted topics per demographic</li>
</ol>

<h2>📈 Key Outcome</h2>
<p>
The project demonstrates how to:
</p>

<ul>
<li>Segment unstructured text data by demographics</li>
<li>Extract meaningful linguistic features</li>
<li>Identify dominant discussion topics across user groups</li>
</ul>

<h2>📌 Notes</h2>
<ul>
<li>Topic interpretation is partially manual due to LDA limitations</li>
<li>Results depend on preprocessing choices and parameter tuning</li>
</ul>
