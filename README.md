# Music Recommendation System

A comprehensive music recommendation system that uses machine learning algorithms to suggest songs based on audio features and user preferences. The system analyzes Spotify's audio features to create personalized music recommendations.

## Features

- **Audio Feature Analysis**: Analyzes 15+ audio features including danceability, energy, valence, acousticness, and more
- **K-Means Clustering**: Groups similar songs and artists using unsupervised learning
- **Spotify Integration**: Real-time song search and feature extraction using Spotify Web API
- **Interactive Visualizations**: Beautiful plots showing music trends, artist characteristics, and cluster distributions
- **Content-Based Filtering**: Recommends songs based on audio similarity using cosine distance
- **Multi-Dataset Support**: Works with songs, artists, and year-based aggregated data

## Dataset

The project includes three main datasets:

- **`data.csv`** (170,653 songs): Complete song dataset with audio features from 1921-2020
- **`data_by_artist.csv`** (28,680 artists): Aggregated features by artist
- **`data_by_year.csv`** (100 years): Yearly aggregated music trends from 1921-2020

### Audio Features Analyzed

- **Valence**: Musical positivity (0.0 = negative, 1.0 = positive)
- **Energy**: Perceptual measure of intensity and power (0.0 = low, 1.0 = high)
- **Danceability**: How suitable a track is for dancing (0.0 = not danceable, 1.0 = very danceable)
- **Acousticness**: Confidence measure of whether the track is acoustic (0.0 = not acoustic, 1.0 = acoustic)
- **Instrumentalness**: Predicts whether a track contains no vocals (0.0 = vocal, 1.0 = instrumental)
- **Liveness**: Detects the presence of an audience in the recording (0.0 = studio, 1.0 = live)
- **Loudness**: Overall loudness in decibels (dB)
- **Speechiness**: Detects the presence of spoken words (0.0 = music, 1.0 = speech)
- **Tempo**: Overall estimated tempo in beats per minute (BPM)
- **Duration**: Track duration in milliseconds
- **Popularity**: Track popularity score (0-100)
- **Key**: Key the track is in (0-11)
- **Mode**: Major (1) or minor (0)
- **Explicit**: Whether the track contains explicit content (0 or 1)

## Installation

### Prerequisites

- Python 3.7+
- Jupyter Notebook
- Spotify Developer Account (for API access)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/whereizmyCODE/Music-Recommendation.git
   cd Music-Recommendation
   ```

2. **Install required packages**
   ```bash
   pip install numpy pandas seaborn plotly matplotlib scikit-learn scipy spotipy yellowbrick
   ```

3. **Spotify API Setup**
   - Go to [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
   - Create a new app and get your Client ID and Client Secret
   - Update the credentials in the notebook:
   ```python
   sp = spotipy.Spotify(auth_manager=SpotifyClientCredentials(
       client_id="YOUR_CLIENT_ID", 
       client_secret="YOUR_CLIENT_SECRET"
   ))
   ```

## Usage

### Running the Analysis

1. **Open the Jupyter Notebook**
   ```bash
   jupyter notebook "Music Recommendation System.ipynb"
   ```

2. **Execute cells sequentially** to:
   - Load and explore the datasets
   - Perform feature correlation analysis
   - Visualize music trends by decade and year
   - Cluster artists and songs using K-Means
   - Generate interactive visualizations with t-SNE and PCA

### Getting Recommendations

The system provides a `recommend_songs()` function that takes a list of songs and returns similar recommendations:

```python
# Example: Get recommendations based on a song
recommendations = recommend_songs(
    [{'name': 'The Real Slim Shady', 'year': 2000}], 
    data, 
    n_songs=10
)

# Print recommendations
for song in recommendations:
    print(f"{song['name']} by {song['artists']} ({song['year']})")
```

### Example Recommendations

Try these example queries:
- `{'name': 'The Real Slim Shady', 'year': 2000}`
- `{'name': 'Wish You Were Here', 'year': 1975}`
- `{'name': 'Take Me Home, Country Roads', 'year': 1971}`

## Methodology

### 1. Data Preprocessing
- Standardized audio features using StandardScaler
- Handled missing values and data type conversions
- Created decade-based groupings for trend analysis

### 2. Clustering
- **Artist Clustering**: 10 clusters using K-Means on standardized features
- **Song Clustering**: 20 clusters for more granular song grouping
- **Dimensionality Reduction**: t-SNE for artist visualization, PCA for song visualization

### 3. Recommendation Algorithm
- **Content-Based Filtering**: Uses cosine similarity on audio features
- **Mean Vector Approach**: Creates representative vectors for input songs
- **Distance-Based Ranking**: Recommends songs with smallest cosine distances

### 4. Visualization
- **Feature Correlation**: Yellowbrick correlation matrix
- **Trend Analysis**: Plotly line charts showing feature evolution over time
- **Cluster Visualization**: Interactive scatter plots with hover information
- **Artist Comparison**: Bar charts comparing top artists' characteristics

## Key Insights

The analysis reveals several interesting patterns:

- **Music Evolution**: Clear trends in audio features over decades
- **Artist Clustering**: Similar artists grouped by musical style and characteristics
- **Feature Correlations**: Strong relationships between certain audio features
- **Popularity Factors**: Energy and danceability show positive correlation with popularity

## Technical Stack

- **Python**: Core programming language
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Scikit-learn**: Machine learning algorithms
- **Plotly**: Interactive visualizations
- **Matplotlib/Seaborn**: Static plotting
- **Spotipy**: Spotify Web API integration
- **Yellowbrick**: Model visualization

## Project Structure

```
Music-Recommendation-main/
├── data.csv                 # Main song dataset (170K+ songs)
├── data_by_artist.csv       # Artist-aggregated data (28K+ artists)
├── data_by_year.csv         # Yearly aggregated trends (1921-2020)
├── Music Recommendation System.ipynb  # Main analysis notebook
└── README.md               # This file
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Areas for Improvement
- Implement collaborative filtering
- Add user preference learning
- Create a web interface
- Add more sophisticated recommendation algorithms
- Implement real-time recommendation API

## Acknowledgments

- **Spotify**: For providing the comprehensive audio features dataset
- **Spotify Web API**: For real-time song search and feature extraction
- **Scikit-learn**: For machine learning algorithms and tools
- **Plotly**: For beautiful interactive visualizations

---

**Note**: This project is for educational and research purposes. Make sure to comply with Spotify's Terms of Service when using their API.
