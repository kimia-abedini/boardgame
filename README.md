 # 🎲 Board Game Ontology

A comprehensive database and ontology system for board games, featuring detailed categorization of mechanics, themes, subcategories, and user ratings from BoardGameGeek (BGG).


### 👩‍🎓📚 this project
the Project of Graph database Prof. Gianmaria Silvello
University of Padova 2023-24

author: Kimia Abedini
## 📊 Project Overview

This project provides a rich, structured dataset of **21,925 board games** with extensive metadata including game mechanics, themes, player statistics, ratings, and community recommendations. The ontology enables advanced querying, analysis, and recommendation systems for board game enthusiasts, researchers, and developers.

## 🗂️ Dataset Structure

### Core Data Files

#### 📦 **games.csv** (21,925 games × 45 attributes)
The primary dataset containing comprehensive information about each board game:

**Game Identity & Description**
- `BGGId`: Unique BoardGameGeek identifier
- `Name`: Game title
- `Description`: Full game description
- `YearPublished`: Publication year
- `ImagePath`: Path to game cover image

**Ratings & Rankings**
- `AvgRating`: Average user rating
- `BayesAvgRating`: Bayesian average rating
- `StdDev`: Rating standard deviation
- `NumUserRatings`: Total number of user ratings
- `Rank:boardgame`: Overall board game rank
- `Rank:strategygames`, `Rank:abstracts`, `Rank:familygames`, etc.

**Player Configuration**
- `MinPlayers` / `MaxPlayers`: Player count range
- `BestPlayers`: Community-recommended optimal player count
- `GoodPlayers`: Suitable player counts
- `ComAgeRec`: Community age recommendation
- `MfgAgeRec`: Manufacturer age recommendation

**Gameplay Duration**
- `MfgPlaytime`: Manufacturer estimated playtime
- `ComMinPlaytime` / `ComMaxPlaytime`: Community-reported playtime range

**Complexity & Ownership**
- `GameWeight`: Complexity rating (1-5 scale)
- `NumOwned`: Number of users who own the game
- `NumWant` / `NumWish`: Users wanting/wishing for the game

**Categories** (Binary flags)
- `Cat:Thematic`, `Cat:Strategy`, `Cat:War`, `Cat:Family`, `Cat:CGS`, `Cat:Abstract`, `Cat:Party`, `Cat:Childrens`

**Metadata**
- `NumAlternates`, `NumExpansions`, `NumImplementations`
- `IsReimplementation`: Whether game is a reimplementation
- `Kickstarted`: Kickstarter-funded flag
- `Family`: Game family/series

---

#### 🎯 **mechanics.csv** (21,925 games × 158 mechanics)
Binary matrix indicating which game mechanics each game employs:

**Core Mechanics Examples**
- Worker Placement, Deck Building, Dice Rolling
- Hand Management, Set Collection, Tile Placement
- Area Majority/Influence, Auction/Bidding
- Variable Player Powers, Cooperative Game

**Advanced Mechanics**
- Action Queue, Programmed Movement, Legacy Game
- Tech Trees/Tech Tracks, Hidden Roles
- Push Your Luck, Negotiation, Trading
- Pattern Recognition, Deduction, Memory

*158 total mechanics tracked as binary indicators (0/1)*

---

#### 🎨 **themes.csv** (21,925 games × 218 themes)
Binary matrix categorizing games by thematic content:

**Popular Themes**
- Fantasy, Science Fiction, Medieval, Ancient
- Horror, Zombies, Pirates, Space Exploration
- Economic, Civilization, City Building
- Adventure, Fighting, Racing, Sports

**Specific Theme Examples**
- Cthulhu Mythos, Steampunk, Cyberpunk
- Vikings, Samurai, Ninjas, Gladiators
- Video Game Themes (Pokémon, Minecraft, Tetris)
- Time Travel, Post-Apocalyptic, Alternate History

*218 total themes tracked as binary indicators (0/1)*

---

#### 📑 **subcategories.csv** (21,925 games × 11 subcategories)
High-level game categorization:

- **Exploration**: Exploration-focused games
- **Miniatures**: Games featuring miniatures
- **Territory Building**: Territory control games
- **Card Game**: Card-based games
- **Educational**: Educational games
- **Puzzle**: Puzzle games
- **Collectible Components**: CCGs/TCGs
- **Word Game**: Word-based games
- **Print & Play**: Print-and-play games
- **Electronic**: Electronic/digital hybrid games

---

#### 📋 **subcategory_data.csv** (10 subcategories)
Metadata definitions for subcategories:
- `SubID`: Subcategory identifier
- `Title`: Subcategory name
- `Description`: Detailed subcategory description

---

### Query Results

#### 📈 **queryresult.csv** (466,138 ratings)
User rating data:
- `username`: User identifier
- `name`: Game name
- `ratings`: User's rating

#### 📊 **queryresultcomplex.csv** (10,712 aggregated ratings)
Aggregated rating statistics:
- `username`: User identifier
- `name`: Game name
- `ratings`: User's rating
- `avg_rating`: Average rating for context

---

## 🔍 Key Features

### Rich Categorization System
- **158 distinct game mechanics** for detailed gameplay analysis
- **218 thematic elements** for content-based filtering
- **11 high-level subcategories** for broad classification
- **8 categorical rankings** (Strategy, Family, War, Party, etc.)

### Comprehensive Metadata
- Community-driven recommendations (best player counts, playtime)
- Multiple rating systems (average, Bayesian average)
- Ownership and popularity metrics
- Complexity ratings for skill matching

### User Engagement Data
- Nearly **half a million user ratings**
- Username-based rating tracking
- Want/wish list statistics

---

## 💡 Use Cases

### Recommendation Systems
Build intelligent game recommendation engines based on:
- Similar mechanics and themes
- Complexity and player preferences
- Rating patterns and collaborative filtering

### Data Analysis & Research
- Trend analysis in game design over time
- Correlation between mechanics and ratings
- Player count optimization studies
- Complexity vs. popularity analysis

### Game Discovery
- Multi-dimensional filtering (mechanics + themes + complexity)
- Similar game identification
- Niche game exploration by specific mechanics/themes

### Educational Applications
- Game design pattern analysis
- Market research for publishers
- Academic research in ludology

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy jupyter
```

### Loading the Data
```python
import pandas as pd

# Load main datasets
games = pd.read_csv('games.csv')
mechanics = pd.read_csv('mechanics.csv')
themes = pd.read_csv('themes.csv')
subcategories = pd.read_csv('subcategories.csv')

# Load rating data
ratings = pd.read_csv('queryresult.csv')
```

### Example Queries

**Find highly-rated cooperative games:**
```python
coop_games = games[
    (games['Cat:Strategy'] == 1) & 
    (games['BayesAvgRating'] > 7.5)
].merge(
    mechanics[mechanics['Cooperative Game'] == 1], 
    on='BGGId'
)
```

**Analyze theme popularity over time:**
```python
theme_trends = games.merge(themes, on='BGGId')
yearly_fantasy = theme_trends.groupby('YearPublished')['Fantasy'].sum()
```

---

## 📁 Additional Files

- **BoardGame.ipynb**: Jupyter notebook with analysis examples
- **query.txt**: SQL query for basic rating extraction
- **query-complex.txt**: Advanced SQL query for aggregated ratings
- **Board_Game___GD1.pdf**: Project documentation

---

## 📊 Data Statistics

| Metric | Value |
|--------|-------|
| Total Games | 21,925 |
| Game Mechanics | 158 |
| Themes | 218 |
| Subcategories | 11 |
| User Ratings | 466,138 |
| Year Range | Historical to 2025+ |
| Rating Scale | 1-10 |

---

## 🎯 Data Quality

- **Completeness**: Comprehensive coverage of popular and niche games
- **Accuracy**: Data sourced from BoardGameGeek community
- **Consistency**: Standardized binary encoding for mechanics/themes
- **Freshness**: Regular updates from BGG database

---

## 🤝 Contributing

This ontology is designed to be extensible. Potential contributions:
- Additional game mechanics as they emerge
- New thematic categories
- Enhanced rating algorithms
- Integration with external APIs

---

## 📜 Data Source

Data compiled from **BoardGameGeek (BGG)**, the largest online board game database and community.

---

## 🔗 Related Resources

- [BoardGameGeek](https://boardgamegeek.com)
- [BGG XML API Documentation](https://boardgamegeek.com/wiki/page/BGG_XML_API2)
- [Game Mechanics Glossary](https://boardgamegeek.com/browse/boardgamemechanic)

---

## 📝 License

Please respect BoardGameGeek's terms of service when using this data. This dataset is intended for educational, research, and personal use.

---

## ⭐ Acknowledgments

- BoardGameGeek community for comprehensive game data
- Contributors to game ratings and recommendations
- Board game designers and publishers

---

**Built with ❤️ for board game enthusiasts, data scientists, and game designers**
