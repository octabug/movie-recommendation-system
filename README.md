# Movie Recommendation System

A hybrid movie recommendation system built using Python, combining content-based filtering and collaborative filtering to recommend movies.

## About the Project

This project explores how recommendation systems can use movie information and user rating patterns to suggest similar movies.

I implemented three approaches:

1. Content-Based Filtering
2. Collaborative Filtering
3. Hybrid Recommendation

The goal was to understand how these techniques work individually and how they can be combined into one recommendation system.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Dataset

The project uses the [MovieLens Latest Small Dataset](https://grouplens.org/datasets/movielens/latest/) provided by GroupLens Research.

Dataset statistics:

- 9,742 movies
- 100,836 ratings
- 610 users
- Movie genres, tags and ratings

## Recommendation Techniques

### 1. Content-Based Filtering

Movie titles, genres and tags are combined into textual features.

TF-IDF (Term Frequency–Inverse Document Frequency) converts this text into numerical vectors.

Cosine similarity is then used to identify movies with similar content.

## Results

### Collaborative Filtering
![Collaborative Recommendations](screenshots/collaborative-recommendations.png)

### Hybrid Recommendations
![Hybrid Recommendations](screenshots/hybrid-recommendations.png)

### 2. Collaborative Filtering

A user-movie rating matrix is created using the ratings dataset.

Each movie is represented by its ratings across users. Cosine similarity is used to find movies with similar rating patterns.

Missing ratings are filled with zero in this baseline implementation.

### 3. Hybrid Recommendation

The content-based and collaborative similarity scores are combined using equal weights:

`Hybrid Score = 0.5 × Content Similarity + 0.5 × Collaborative Similarity`

The resulting scores are used to rank recommended movies.

## Project Structure

```text
movie-recommendation-system/
│
├── Movie_Recommendation_System.ipynb
├── README.md
├── movies.csv
├── ratings.csv
├── tags.csv
├── requirements.txt
│
└── screenshots/
    ├── collaborative-recommendations.png
    └── hybrid-recommendations.png
```

## How to Run

### Option 1: Google Colab

1. Download or clone this repository.
2. Open `Movie_Recommendation_System.ipynb` in Google Colab.
3. Upload the three CSV files into the Colab environment.
4. Run the notebook cells in order.

### Option 2: Local Environment

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open the notebook using Jupyter Notebook or JupyterLab and run the cells in order.

Make sure the dataset CSV files are placed in the expected folder structure used by the notebook.

## Limitations

- The hybrid model currently gives equal weight to both recommendation approaches.
- Missing ratings are represented as zero in the collaborative filtering matrix.
- The system uses a basic cosine-similarity approach rather than advanced recommendation algorithms.
- Similarity scores do not represent the probability that a user will enjoy a movie.
- Formal evaluation using metrics such as Precision@K and Recall@K has not yet been implemented.
- Recommendation quality depends on the coverage and quality of the dataset.

## Future Improvements

- Experiment with different hybrid weighting strategies.
- Implement formal recommendation evaluation metrics.
- Explore matrix factorization techniques.
- Experiment with more advanced collaborative filtering methods.
- Improve recommendation quality through additional features.

## What I Learned

Through this project, I gained practical experience with data preprocessing, exploratory data analysis, TF-IDF, cosine similarity, user-movie rating matrices, collaborative filtering and hybrid recommendation techniques.

## Dataset Credits

MovieLens Latest Small Dataset  
GroupLens Research, University of Minnesota.

https://grouplens.org/datasets/movielens/latest/
