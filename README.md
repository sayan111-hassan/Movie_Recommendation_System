Movie Recommendation System
A Python-based movie recommendation project built with Collaborative Filtering, Content-Based Filtering, and a Hybrid Recommendation approach. The project uses movie ratings and genre information to recommend movies to existing and new users.
Features
- Loads movie, user, and rating data from an Excel workbook.
- Explores rating distributions, movie genres, user activity, missing values, and rating-matrix sparsity.
- Builds a user–movie rating matrix and applies Truncated Singular Value Decomposition (SVD).
- Compares SVD models with different latent-factor counts using test-set RMSE.
- Recommends movies to existing users while excluding movies they have already rated.
- Generates recommendations for a new user from a small set of movie ratings.
- Finds similar movies using cosine similarity between latent movie representations.
- Creates content-based recommendations using movie genre features and Bayesian-weighted average ratings.
- Combines collaborative and content-based scores in a hybrid recommender.
- Exports the trained model data to model.pkl.
Technology Stack
- Python
- Jupyter Notebook / Google Colab
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- pickle (Python standard library)
Project Structure
movie-recommendation-system/
├── Movie_Recommendation_System.ipynb
├── Movie_Ratings.xlsx        # Required input workbook; not included
├── model.pkl                 # Generated when the notebook is run
├── requirements.txt
├── README.md
└── .gitignore
Dataset Requirements
The notebook expects an Excel workbook named Movie_Ratings.xlsx containing these three worksheets:
Worksheet	Purpose
movies	Movie IDs, movie titles, and binary genre columns
users	User information
ratings	User IDs, movie IDs, and ratings
The notebook reads the worksheets using:
movies = pd.read_excel("Movie_Ratings.xlsx", sheet_name="movies")
users = pd.read_excel("Movie_Ratings.xlsx", sheet_name="users")
ratings = pd.read_excel("Movie_Ratings.xlsx", sheet_name="ratings")
The movie table is expected to contain Movie_ID and Movie_Title, followed by the genre indicator columns. The ratings table is expected to contain User_ID, Movie_ID, and Rating.

Dataset note: The Excel workbook is an input dependency and is not included in this repository by default. Add it locally before running the notebook. Only publish the dataset if its licence and usage terms allow redistribution.
Installation
1. Clone this repository:
   git clone https://github.com/sayan_hassan111/movie-recommendation-system.git
   cd movie-recommendation-system
2. (Recommended) Create and activate a virtual environment:
   Windows
   python -m venv .venv
   .venv\Scripts\activate
   macOS / Linux
   python3 -m venv .venv
   source .venv/bin/activate
3. Install the dependencies:
   pip install -r requirements.txt
4. Place Movie_Ratings.xlsx in the project root directory.
Run the Notebook
Start Jupyter:
jupyter notebook
Open Movie_Recommendation_System.ipynb and run the cells from top to bottom.

Alternatively, upload the notebook to Google Colab. The notebook includes a file-upload step for Movie_Ratings.xlsx when the workbook is not found in the current working directory.
Recommendation Methods
1. Collaborative Filtering (SVD)
The notebook creates a user–movie rating matrix, subtracts each user's mean rating, and fills unrated entries with zero for matrix factorization. TruncatedSVD learns latent user and movie factors. The notebook compares several component counts using Root Mean Squared Error (RMSE).
2. Similar-Movie Recommendations
Movie representations are built from the learned SVD components. Cosine similarity is used to find movies with similar latent representations.
3. Content-Based Filtering
The content-based method uses the movie genre indicator columns to build a user genre profile from the movies they rated. It also incorporates a Bayesian-weighted average rating to reduce the influence of movies with very few ratings.
4. Hybrid Recommendations
The hybrid method combines normalized collaborative-filtering and content-based scores. The notebook's default collaborative weight is 0.6:
recommend_hybrid(user_ratings, n=10, w_collab=0.6, min_votes=20)
Example Usage
The notebook demonstrates recommendations for a new user by providing movie titles and ratings:
new_user = {
    "Usual Suspects, The (1995)": 5,
    "Mr. Holland's Opus (1995)": 3,
    "Batman Forever (1995)": 5,
    "Shawshank Redemption, The (1994)": 5,
    "Ace Ventura: Pet Detective (1994)": 4,
}

recommend_new_user(new_user)
recommend_content(new_user)
recommend_hybrid(new_user)
Movie titles must match the titles in the workbook. The recommendation functions also support parameters such as the number of recommendations (n) and minimum vote threshold (min_votes).
Model Export
At the end of the notebook, selected model information is saved to a pickle file:
with open("model.pkl", "wb") as f:
    pickle.dump(model, f)
The exported dictionary contains movie IDs, titles, genre information, SVD components, Bayesian ratings, vote counts, and the global mean rating.

Important: Only load pickle files from trusted sources. The notebook currently exports model data; it does not provide a separate production-ready prediction API or web application.
Evaluation
The notebook creates an 80/20 train/test split of the ratings and reports RMSE for a user-average baseline and SVD models with different numbers of latent factors. Run the notebook to obtain the results for your copy of the dataset. No fixed performance score is claimed in this README.
Limitations
- Recommendations depend on the structure and quality of the supplied Excel workbook.
- New users need to provide some movie ratings for the demonstrated recommendation workflow.
- The current implementation is a notebook-based experiment, not a deployed application.
- The notebook's SVD component selection is evaluated on the held-out test split; for a rigorous final evaluation, use a separate validation set for model selection and reserve the test set for final reporting.
Future Improvements
- Add a user-friendly web interface with Streamlit or Flask.
- Add a proper validation split and more recommendation metrics.
- Improve cold-start handling for users and movies.
- Save and load model artefacts through a dedicated reusable module.
- Add automated tests and a reproducible data-preparation pipeline.
Author
Sayan Hassan
GitHub: @sayan_hassan111
