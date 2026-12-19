# Movie Recommendation System

A movie recommendation system built using Python and machine learning concepts. It recommends movies based on genre similarity and popularity ratings.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- CountVectorizer
- Cosine Similarity
- Google Colab

## Dataset

This project uses the fictional movie and ratings datasets provided by VirtualWorks for internship practice.

- Movies: 640
- Ratings: 41,866
- Users: 520
- Genres: 17

The dataset contains movies, genres, user ratings and timestamps.

## 1. Content-Based Recommendation

Movie genres are converted into numerical vectors using CountVectorizer.

Cosine similarity is used to identify movies with similar genres.

The `recommend(title, n=5)` function returns the five most similar movies.

It also handles movie titles that are not available in the dataset with a clear message.

## 2. Example Recommendations

### Hidden Harbours (2011)
Genres: Horror | Thriller

Example recommendations:
- The Velvet Bazaar (2009)
- Broken Mirrors (1997)
- The Wild Station (1996)
- The Burning Echo (2013)
- The Wild Satellite (1997)

Similarity: 1.0

### Burning Lighthouses (2008)
Genres: War | Drama | Romance

Example recommendations:
- Paper Harbours (2002)
- Aanya and the Monsoon (2012)
- The Copper Orbit (1998)
- Circus of Kalindi (2009)
- The Velvet Lantern (2010)

Similarity: 0.816497

### Compass of Neelgiri (1997)
Genres: Musical | Romance

Example recommendations:
- Priya and the Satellite (2001)
- The Secret Tide (2012)
- The Lucky Lighthouse 2 (2006)
- Monastery of Kalindi (2000)
- Harbour of Ravipur (2011)

Similarity: 1.0

## 3. Popularity-Based Recommendation

Average ratings and rating counts were calculated for each movie.

A minimum of 10 ratings was selected to reduce the influence of movies with very few user ratings.

- Total movies: 640
- Movies retained: 622
- Movies excluded: 18

The highest-rated movie after filtering was Compass of Neelgiri 2 (2002), with an average rating of 4.94 from 25 ratings.

## 4. Cold-Start Problem

The cold-start problem occurs when a new user or a new movie has insufficient rating information.

A popularity-based or collaborative filtering system may struggle to recommend a new movie without sufficient ratings.

Content-based filtering can still recommend a new movie using its available genre information.

## 5. Conclusion

The project successfully implements content-based and popularity-based movie recommendation methods. Content-based filtering identifies movies with similar genres using cosine similarity, while the popularity baseline ranks movies based on average ratings and a minimum rating threshold.

Testing with three movies demonstrated that the recommendation function returns relevant genre-based results and handles unavailable movie titles correctly.

## How to Run

1. Download or clone this repository.
2. Open `recommender_starter.ipynb` using Google Colab.
3. Upload `movies.csv` and `ratings.csv`.
4. Run the notebook cells in order.

## Dataset Credits

The fictional movies, users and ratings were created by VirtualWorks for internship practice. They are used for educational and portfolio purposes.
