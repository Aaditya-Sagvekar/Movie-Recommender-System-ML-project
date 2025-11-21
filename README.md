This project builds a content-based movie recommendation system using metadata from the TMDB 5000 Movie Dataset. The model recommends movies based on similarity in descriptions, genres, cast, crew, and keywords using NLP and cosine similarity.
📁 Dataset
The project uses the TMDB 5000 Movie Dataset, which contains detailed metadata for 5,000 movies.
Files used:
tmdb_5000_movies.csv
tmdb_5000_credits.csv
These datasets include information such as:
Movie titles
Plot summaries
Genres
Cast and crew
Keywords
Popularity and vote metrics
🚀 Features
Converts complex movie metadata into structured features
Cleans and processes text using NLP
Uses stemming to normalize words
Vectorizes metadata using CountVectorizer
Calculates cosine similarity between movies
Provides a recommend(movie) function to generate similar movie suggestions
Saves processed data and similarity matrices for deployment
🧠 Workflow Overview
1. Data Loading
Load both TMDB movies and credits datasets and merge on the movie title.
2. Data Cleaning & Preprocessing
Remove duplicates and null values
Parse JSON fields (genres, keywords, cast, crew)
Extract directors
Limit cast to top 3 actors
Create a combined textual representation (tags)
3. NLP-Based Processing
Convert lists into strings
Apply stemming
Vectorize tags using:
CountVectorizer(max_features=5000, stop_words='english')
4. Similarity Calculation
Compute cosine similarity between all movie vectors.
5. Recommendation Function
recommend('Avatar')
Returns the top 5 most similar movies using similarity scores.
6. Exporting Artifacts
The notebook saves:
movie_dict.pkl
movies.pkl
similarity.pkl
These can be used directly in deployment apps (Flask/Streamlit).
🛠 Technologies Used
Python
Pandas
NumPy
NLTK (Natural Language Processing)

Scikit-learn
