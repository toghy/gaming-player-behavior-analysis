# 🎮 Gaming Player Behavior Analysis

**Who plays the most, and do they spend the most?** This project looks at the behavior of 40,034 players in an online gaming dataset. I explored the data in Python and turned the findings into a four-page, game-themed **Power BI** report.

![Level 1 – Character Select](images/bi1.png)

---

## 🎯 Goals

- Understand how engaged players are and what separates highly engaged players from the rest
- Check whether demographics (age, gender) drive genre preference
- Find out whether more play time leads to more in-game purchases
- Turn the findings into a concrete, testable business action

## 🗂️ Repository Structure

```
├── FinalGitHub.ipynb   # Data quality checks, EDA and summary tables (Python)
├── images/             # Screenshots of the Power BI report
│   ├── bi1.png
│   ├── bi2.png
│   ├── bi3.png
│   └── bi4.png
└── README.md
```

## 📁 Dataset

- **40,034 players, 12 columns:** demographics (Age, Gender, Location), game details (GameGenre, GameDifficulty), behavior (SessionsPerWeek, AvgSessionDurationMinutes, PlayerLevel, AchievementsUnlocked), InGamePurchases (0/1) and EngagementLevel (Low / Medium / High)
- **Data quality:** no missing values, no duplicate rows, no duplicate player IDs
- **Source:** Kaggle, *Predict Online Gaming Behavior Dataset*

## 🛠️ Tools

| Step | Tools |
|---|---|
| Data cleaning & EDA | Python, pandas, Matplotlib, Jupyter Notebook |
| Reporting | Power BI (custom pixel-art theme, Region slicer) |

## 🔍 Approach

1. **Data quality check:** schema, data types, missing values, duplicates
2. **Exploratory analysis:** distributions of numeric and categorical features
3. **Engagement analysis:** average sessions per week and session length by engagement level
4. **Segment analysis:** engagement by genre, genre by age and gender, purchases by play pattern
5. **Storytelling:** a four-level Power BI report, with each page answering one question

## 📊 The Power BI Report: Four Levels

### Level 1 · Character Select: *"40K players: 1 in 5 hits the shop"*
![Level 1](images/bi1.png)
- **20.1%** of players make in-game purchases
- An average player plays **9.5 sessions a week**, each about **95 minutes** long
- Engagement: **48.4%** medium, **25.8%** low, **25.8%** high

### Level 2 · Grind: *"Tryhards play 3x as often, 2x as long"*
![Level 2](images/bi2.png)
| Engagement | Sessions / week | Session length (min) |
|---|---|---|
| Low | 4.5 | 67 |
| Medium | 9.6 | 90 |
| High | **14.3** | **132** |

### Level 3 · Class Select: *"Age and gender don't pick your class"*
![Level 3](images/bi3.png)
- Every gender and age group (15–49) splits almost evenly across the five genres: about **20 out of every 100 players** in each
- Engagement levels are also nearly identical across genres, so genre is not a meaningful lever for engagement

### Level 4 · Boss Fight: *"Playing more doesn't mean spending more"*
![Level 4](images/bi4.png)
| Play pattern | High engagement | Purchase rate |
|---|---|---|
| Rarely / short play | 3.2% | 19.7% |
| Rarely / long play | 7.0% | 19.8% |
| Often / short play | 11.2% | 20.3% |
| Often / long play | **83.0%** | 20.5% |

Players who play often and for long sessions are by far the most engaged, but they buy at almost the same rate as everyone else.

## 💡 Key Insights

1. **Engagement is about frequency × duration.** Highly engaged players play about 3x as often and 2x as long as low-engagement players.
2. **Demographics don't explain preference.** Age and gender have virtually no effect on genre choice.
3. **Engagement ≠ monetization.** The purchase rate stays at about 20% no matter how much someone plays.

## 🏁 Next Quest: Recommendation

There are **7,839 players** who play often and for long sessions but have never bought anything. They are already hooked, so the gap is in conversion, not engagement. The recommendation: **show this segment a first-purchase offer and measure its impact with an A/B test.**

## ▶️ Running the Notebook

```bash
git clone https://github.com/toghy/gaming-player-behavior-analysis.git
cd gaming-player-behavior-analysis
pip install pandas matplotlib jupyter
```

Download the dataset from Kaggle, update `file_path` in the first cell to point to your CSV, and run the notebook.

## 👤 Author

**Tolga** · Data Analyst · Founder @ Leidar
[GitHub](https://github.com/toghy)
