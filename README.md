# Spotify Recommendations

NEXIS Entertainment project, Spring 2025

## Overview
An exploratory project that collects data on artists associated with New York State cities from the Spotify API and groups similar artists, as a first step toward a local artist recommender.

## Data
Collected with the Spotify Web API using `spotipy`. The final dataset, `new_york_artists_combined_new.csv`, has 933 rows from searches for six places: New York, Buffalo, Rochester, Rome, Albany and Kingston.

Each row includes the artist's name, top song, city, genres and follower count. The `number_of_total_streams` column holds Spotify's 0–100 popularity score for the top song, not a stream count.

## Approach
1. **Collection:** searched Spotify by city, pulled each artist's details and top track, and handled API rate limits.
2. **Exploration:** charted popularity, cities and genres. Top-song popularity and follower count had a moderate correlation (0.53).
3. **Preprocessing:** one-hot encoded genres, label encoded text columns, and dropped monthly listeners, which wasn't available.
4. **Clustering:** scaled the features and used K-Means to group artists into 3 clusters.
5. **Classification baseline:** trained a decision tree to predict the artist, with an 80/20 train/test split.

## Results and limitations
- The decision tree reached about 4% accuracy. Almost every artist appears only once, so predicting an exact artist isn't a good fit for this data.
- City labels come from search matches, not verified hometowns, so some may be wrong.
- The project doesn't generate recommendations yet. A next step would be suggesting artists with similar genres and popularity.

## What I worked on
I worked on scraping the data using the API, training the models used, as well as optimizing it so that we could have better results.

## Tools
Python, pandas, scikit-learn, Matplotlib, Spotipy
