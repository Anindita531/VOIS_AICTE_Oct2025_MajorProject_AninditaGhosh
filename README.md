# 🎬 Netflix Data Analysis using Python & Pandas

## 📖 Overview
This project analyzes Netflix's movie and TV show dataset to uncover insights about content trends, ratings, popular directors, and country-wise distribution.  
It uses **Python**, **Pandas**, and **Matplotlib/Seaborn** for data cleaning, exploration, and visualization.

---

## 🧾 Dataset
The dataset (`netflix_titles.csv`) contains information about all movies and TV shows available on Netflix as of 2021.

### 📊 Columns Description:
| Column Name | Description |
|--------------|--------------|
| `Show_Id` | Unique ID for each show/movie |
| `Category` | Type of content (Movie/TV Show) |
| `Title` | Name of the show/movie |
| `Director` | Director’s name |
| `Cast` | Actors/Actresses involved |
| `Country` | Country of production |
| `Release_Date` | Date it was released on Netflix |
| `Rating` | Maturity rating (e.g., TV-MA, PG-13) |
| `Duration` | Duration of movie/show |
| `Type` | Genre or content type |
| `Description` | Short summary of the content |

---

## ⚙️ Technologies Used
- Python 🐍  
- Pandas  
- Matplotlib  
- Seaborn  
- Jupyter Notebook / VS Code  

---

## 🚀 Steps Performed

### 1️⃣ Data Loading
```python
import pandas as pd
df = pd.read_csv("netflix_titles.csv")
2️⃣ Data Cleaning
Removed duplicates

Filled missing values (Director, Country, Rating)

Converted Release_Date to datetime format

3️⃣ Exploratory Data Analysis (EDA)
Count of Movies vs TV Shows

Top 10 countries with most Netflix content

Most common maturity ratings

Year-wise content addition trend

Top directors by number of works

4️⃣ Data Visualization
Bar plots for content type

Horizontal bar chart for top countries

Yearly trends visualization

5️⃣ Insights
📌 Movies dominate Netflix’s library
📌 The U.S. and India produce most Netflix titles
📌 Majority of content is rated TV-MA
📌 Number of releases has increased significantly after 2015

📂 Folder Structure
Copy code
📁 Netflix-Data-Analysis
│
├── 📄 netflix_titles.csv
├── 📘 Netflix_Analysis.ipynb
├── 📄 README.md
└── 📊 netflix_cleaned.csv
📈 Future Scope
Create an interactive Power BI / Streamlit dashboard

Build a Content Recommendation System using text similarity on Description

Perform Sentiment Analysis on descriptions or reviews

🧑‍💻 Author
Anindita Ghosh
🎓 B.Tech (IT) | St. Thomas College of Engineering and Technology, Kolkata
📬 Data Science & AI Enthusiast

