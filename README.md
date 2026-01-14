# CodeAlpha_data-visualization-using-python
Data visualization is the graphical representation of information and data using visual elements like charts, graphs, maps, and dashboards to make complex datasets accessible, understandable, and actionable, revealing trends, patterns, and outliers that might be hidden in raw numbers, thereby enabling faster, data-driven decisions. I

import matplotlib.pyplot as plt
import seaborn as sns

# 2. Calculate the value counts for the 'type' column
content_type_distribution = df['type'].value_counts()

# 3. Create a bar plot for content types
plt.figure(figsize=(8, 6))
sns.countplot(x='type', data=df, palette='viridis')
plt.title('Distribution of Content Types (Movies vs. TV Shows)')
plt.xlabel('Content Type')
plt.ylabel('Number of Titles')
plt.show()

# 4. Calculate the value counts for the 'release_year' column
release_year_distribution = df['release_year'].value_counts().sort_index()

# 5. Create a bar plot for release year distribution
plt.figure(figsize=(15, 7))
sns.countplot(x='release_year', data=df, palette='magma')
plt.title('Distribution of Content by Release Year')
plt.xlabel('Release Year')
plt.ylabel('Number of Titles')
# 6. Rotate the x-axis labels for better readability
plt.xticks(rotation=90)
plt.tight_layout()
plt.show()

df['year_added'] = df['date_added'].dt.year

# Count the number of titles added each year
content_added_per_year = df['year_added'].value_counts().sort_index()

# Create a line plot to visualize the trend
plt.figure(figsize=(12, 6))
sns.lineplot(x=content_added_per_year.index, y=content_added_per_year.values)
plt.title('Content Added to Netflix Over Time')
plt.xlabel('Year')
plt.ylabel('Number of Titles Added')
plt.grid(True)
plt.show()

import matplotlib.pyplot as plt
import seaborn as sns

# Calculate the value counts for the 'country' column and get the top 10 countries
top_countries = df['country'].value_counts().head(10)

# Create a bar chart for top countries
plt.figure(figsize=(12, 6))
sns.barplot(x=top_countries.index, y=top_countries.values, palette='viridis')
plt.title('Top 10 Content Producing Countries')
plt.xlabel('Country')
plt.ylabel('Number of Titles')
plt.xticks(rotation=45, ha='right')
plt.tight_layout()
plt.show()

# Calculate the value counts for the 'director' column and get the top 10 directors
top_directors = df['director'].value_counts().head(10)

# Create a bar chart for top directors
plt.figure(figsize=(12, 6))
sns.barplot(x=top_directors.index, y=top_directors.values, palette='magma')
plt.title('Top 10 Directors by Content Count')
plt.xlabel('Director')
plt.ylabel('Number of Titles')
plt.xticks(rotation=45, ha='right')
plt.tight_layout()
plt.show()

import matplotlib.pyplot as plt
import seaborn as sns

# 1. Calculate the value counts for the 'rating' column
content_ratings_distribution = df['rating'].value_counts()

# 2. Create a bar chart for content ratings
plt.figure(figsize=(12, 6))
sns.barplot(x=content_ratings_distribution.index, y=content_ratings_distribution.values, hue=content_ratings_distribution.index, palette='crest', legend=False)
plt.title('Distribution of Content Ratings')
plt.xlabel('Rating')
plt.ylabel('Number of Titles')
plt.xticks(rotation=45, ha='right')
plt.tight_layout()
plt.show()

# 3. Create a new DataFrame by exploding the 'genres' column
exploded_genres = df.explode('genres')

# 4. Calculate the value counts for the exploded genres and get the top 10 most popular genres
top_10_genres = exploded_genres['genres'].value_counts().head(10)

# 5. Create a bar chart for the top 10 most popular genres
plt.figure(figsize=(12, 6))
sns.barplot(x=top_10_genres.index, y=top_10_genres.values, hue=top_10_genres.index, palette='flare', legend=False)
plt.title('Top 10 Most Popular Genres')
plt.xlabel('Genre')
plt.ylabel('Number of Titles')
plt.xticks(rotation=45, ha='right')
plt.tight_layout()
plt.show()
