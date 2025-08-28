# Collaborative Filtering Book Recommender System

This project implements a user-based collaborative filtering recommender system to generate personalized book suggestions from a large-scale user ratings dataset. The core of the project involves processing the data for scalability and applying a similarity algorithm to identify users with similar tastes. 


---

## Project Description

The system is built on the principle of collaborative filtering, which assumes that if two users have similar rating histories, they are likely to have similar tastes in the future. The implementation addresses two key challenges: processing large-scale data efficiently and accurately predicting user preferences.

### Data Processing and Scalability

A major challenge with recommendation datasets is their sparsity and size. To manage this, the data processing pipeline (`preprocess_data.py`) transforms the raw user-book ratings into a high-dimensional **sparse matrix** using Pandas and SciPy. Unlike a traditional dense matrix, a sparse matrix only stores non-zero values (actual ratings), which **significantly reduces memory consumption** and makes computation feasible on standard hardware. The resulting matrix is then saved in the efficient LIBSVM format.

### Recommendation Algorithm

The recommendation logic (`generate_recommendations.py`) uses the processed sparse matrix to generate suggestions. The algorithm works as follows:

1.  **User Similarity Calculation:** The system calculates the similarity between all users by applying **cosine similarity** to their rating vectors. This metric measures the angle between two vectors, effectively quantifying how similar their "taste profiles" are, regardless of how generously they rate books. 
2.  **Neighborhood Identification:** For each user, a "neighborhood" of the top-K most similar users is identified. These neighbors are the basis for making recommendations.
3.  **Rating Prediction:** The system predicts a user's potential rating for a book they have not yet read. This is done by calculating a **weighted average** of the ratings given to that book by the users in the neighborhood. The weights are determined by the similarity scores—ratings from more similar users have a greater influence on the prediction.
4.  **Final Recommendation:** The final output is a ranked list of the top 5 books with the highest predicted ratings for the target user, saved to a CSV file.

---

## Tech Stack

* **Python 3**
* **Pandas:** For data manipulation and processing.
* **NumPy:** For numerical operations.
* **SciPy:** For creating and managing sparse matrices.
* **Scikit-learn:** For calculating cosine similarity.

---

## Usage

To run this project locally:

1.  Clone the repository:
    `git clone https://github.com/YOUR_USERNAME/book-recommender.git`
2.  Install the required dependencies:
    `pip install -r requirements.txt`
3.  Place the `Books.csv` and `Ratings.csv` files into the `/data` directory.
4.  Run the pipeline in order:
    ```bash
    python preprocess_data.py
    python generate_recommendations.py
    ```
    The recommendations will be saved in `Book_Recommendations_Sparse.csv`.