# Data Science — Level 6 SCQF — Full Expanded Lesson Plan
### With World of Warcraft (3.3.5a / Wrath of the Lich King) Examples Throughout

---

> **Who this is for:** Advanced Computing Level 6, Scotland (SCQF Level 6).
> You don't need to be an expert — if you play WoW or understand games, you already know more about data science than you think.
> Every topic here has a real WoW example to help it click.

---

## Outcome 1 — Principles of Data Science

### Topic 1: The Relationship Between AI, Machine Learning, Big Data, and Data Science

Think of these four terms as a set of Russian dolls — each one fits inside a bigger one.

```
[ Data Science ]
    contains
    [ Big Data ]
        + [ Machine Learning ]
            + [ Artificial Intelligence ]
```

---

#### Big Data

**What it is:** Data so large, so fast-moving, or so varied that normal tools like Excel can't handle it properly.

There are 3 Vs of Big Data:
- **Volume** — huge amount of data (millions/billions of rows)
- **Velocity** — data arriving very fast, sometimes in real time
- **Variety** — data in many formats (text, images, numbers, logs)

**WoW Example:**
In Wrath of the Lich King, WoW had over 11 million active subscribers. Each player:
- Logged in/out multiple times per day
- Killed hundreds of NPCs
- Traded items on the Auction House
- Sent messages in chat
- Completed quests with timestamps

That's **billions of events per day**. Blizzard can't put that in a single spreadsheet — it's Big Data.

The WoWAH dataset (our Dataset 1) captured snapshots of 91,065 characters every 10 minutes for over 3 years — that alone is ~36 million rows.

---

#### Machine Learning (ML)

**What it is:** Software that learns from data. Instead of a programmer writing rules like *"if a player does X, do Y"*, the software looks at thousands of examples and figures out the pattern by itself.

How it works (simply):
1. You feed it lots of historical data (input + correct answer)
2. It finds patterns
3. It makes predictions on new data

**WoW Example:**
Imagine training an ML model on WoWAH data:
- Input: character class, race, current level, playtime hours
- Output: will this character reach level 80?

The model learns: "Paladins who play 3+ hours/day tend to reach 80 faster than Rogues who play 1 hour/day." It learned this from the data — no one told it that rule.

---

#### Artificial Intelligence (AI)

**What it is:** The next step beyond ML. AI can reason, adapt, and make decisions in ways that weren't explicitly programmed. It can write its own new rules.

ML is "learning from examples." AI is "thinking for itself."

**WoW Example:**
- NPC bosses in Icecrown Citadel (like Arthas / The Lich King) use AI to decide which player to target, when to use abilities, how to respond to raid positioning
- If players keep stacking in the middle, the AI recognises it and uses an AoE ability accordingly
- Modern game AI like this adapts to player behaviour in real time

---

#### Data Science

**What it is:** The overall field that uses all of the above. A data scientist uses:
- **Big Data** tools to store and process the data
- **ML** to find patterns
- **AI** to build intelligent systems
- Plus **maths/statistics**, **domain knowledge**, and **communication skills**

Data Science = Computer Science + Statistics + Domain Knowledge

**WoW Example:**
A data scientist at Blizzard might:
1. Collect all WoWAH player data (Big Data)
2. Train a model to predict which players will quit (ML)
3. Build a system that automatically sends those players a discount offer (AI-driven)
4. Present the results to the marketing team with charts (Data Science)

---

### Topic 2: Why Data Science Grew — Technology, Economy, and Society

Data science didn't appear overnight. Three forces pushed it forward.

---

#### Technology Drivers

Technology created the conditions for data science to exist.

- **Internet** → billions of people now generate data constantly
- **Smartphones** → always-on devices tracking location, purchases, usage
- **Cloud computing** → cheap storage means we can keep all the data instead of deleting it
- **Faster processors** → can crunch huge datasets in seconds

**WoW Example — Technology:**
Blizzard uses data science in **delivery logistics and server load balancing**. When new content (like Icecrown Citadel) launches, millions of players log in at once. Data science predicts the load, so Blizzard spins up extra servers in advance — preventing crashes.

---

#### Economy Drivers

Money is both a reason for data science to exist, and a benefit of using it.

- Businesses make more money when they understand their customers
- Governments save money by catching tax fraud early
- Banks reduce losses by detecting fraud instantly

**WoW Example — Economy:**
The **Auction House** in WoW is a miniature economy. Sellers post items, buyers buy them, prices fluctuate based on supply/demand. Blizzard can use data science to:
- Detect real-money trading (RMT) — illegal in most servers
- Spot gold farming bots (accounts that farm 24/7 — unusual pattern vs normal players)
- Balance the in-game economy by identifying price manipulation

---

#### Society Drivers

Society means how we live our lives together — health, safety, culture.

- Healthcare → data science predicts which patients need intervention
- Transport → self-driving cars use real-time data
- Education → platforms like Duolingo adapt to your learning speed

**WoW Example — Society:**
WoW has always had problems with **toxic behaviour** — harassment, hate speech in chat. Data science can:
- Analyse chat logs to detect toxic patterns
- Flag accounts for review automatically
- Identify bullying behaviour in guild dynamics
- Build a safer gaming environment

This is a real social issue — online games affect the mental health of millions.

---

### Topic 3: The Data Science Life Cycle and Domain Expertise

Every data science project follows a cycle. The most common one at this level is called **PPDAC**:

```
Problem → Plan → Data → Analysis → Conclusion
   ↑                                     |
   └─────────────────────────────────────┘
              (repeat if needed)
```

---

#### P — Problem

Define **what question you're trying to answer**.

This is harder than it sounds. You need to be specific.

- Bad: "Tell me about WoW players"
- Good: "Which character class reaches level 80 fastest on average, and does race affect levelling speed?"

---

#### P — Plan

**How will you answer the question?**
- What data do you need?
- How will you collect it?
- What analysis methods will you use?

**WoW Example:**
To answer "which class levels fastest?":
- Plan: use the WoWAH dataset, filter by characters that reached level 80, calculate average time from level 1 to 80 per class
- Analysis method: group by class, calculate mean time, create bar chart

---

#### D — Data

**Collect, store, and secure the data.**
- Is the data already available? (WoWAH is free on Kaggle)
- Does it have enough rows? (yes — 91,065 characters)
- Is it clean or does it need fixing? (always needs cleaning)

---

#### A — Analysis

**Look for patterns and insights.**
- Sort, filter, group data
- Use statistical functions (mean, median, standard deviation)
- Create visualisations (charts, graphs)
- Build predictive models

---

#### C — Conclusion

**Communicate the findings.**
- What did the data show?
- Was the original question answered?
- What should be done differently?
- Are there limitations to the analysis?

---

#### Domain Expertise — Why It Matters

A domain expert is someone who **knows the subject deeply** but doesn't necessarily know data science. They help the data scientist understand:
- What the data actually means
- Which questions are worth asking
- Where biases might exist
- What the results mean in context

**WoW Example:**
Imagine a data scientist who has never played WoW. They look at the WoWAH dataset and see a column called "zone". They don't know that:
- "Icecrown" is a high-level zone (level 78-80)
- "Elwynn Forest" is a starting zone (level 1-10)

Without a **domain expert** (a WoW player), the data scientist would make errors — like thinking players in Icecrown are less active because fewer are there (actually fewer go there because it requires high level, not because it's boring).

Domain expert + Data scientist = powerful combination.

---

### Topic 4: Descriptive Analytics vs Predictive Analytics

Two completely different ways of looking at data.

---

#### Descriptive Analytics — "What happened?"

Looks at **past data** to describe what already occurred. It doesn't predict or guess — it just reports facts.

- Sales reports for last month
- Website visitors last week
- Average player level in December 2008

**WoW Example — Descriptive:**
Using the WoWAH dataset, we can describe:
- "In 2008, 34% of characters were playing in Northrend zones"
- "The most popular race was Human at 18%"
- "The average character level in October 2008 was 52"

These are all **facts from past data**. No guessing involved.

---

#### Predictive Analytics — "What will happen?"

Uses past data + statistical models to **forecast future events**. It's educated guessing based on patterns.

- Next month's sales forecast
- Probability a customer will cancel their subscription
- Estimated time for a character to reach level 80

**WoW Example — Predictive:**
Using WoWAH data, we can predict:
- "Based on current levelling speed, this character will reach level 80 in approximately 14 days"
- "Characters in this zone are 73% likely to have quit the game within 30 days"
- "Based on class and guild membership, this player has a 60% chance of clearing ICC25"

These are predictions — they could be wrong, but they're based on real patterns.

---

**Key Difference:**
| | Descriptive | Predictive |
|---|---|---|
| Looks at | Past data | Past data to forecast future |
| Accuracy | 100% accurate (it's historical) | Never 100% — probability |
| Example | "Average level was 52 in Oct 2008" | "Player will reach 80 in 14 days" |
| Tools | Charts, tables, reports | ML models, regression, trend lines |

---

### Topic 5: Open Data and Sources of Open Data

#### What is Open Data?

Open data is data that **anyone can access, use, and share for free** with no restrictions. It's published by governments, universities, charities, and organisations.

Characteristics of open data:
- Freely available
- Machine readable (CSV, JSON, XML etc — not just PDF)
- No copyright restrictions
- Can be reused for any purpose

**WoW Example:**
The WoWAH dataset on Kaggle is open data — it was collected by researchers, published under an open license, and anyone can download and analyse it. Blizzard's own data is NOT open data — they keep player data private.

---

#### Real Sources of Open Data

These are real, working URLs you should know:

| Source | URL | What's in it |
|---|---|---|
| UK Government | data.gov.uk | Transport, crime, NHS, planning |
| Public Health Scotland | opendata.nhs.scot | Scottish health statistics |
| UNICEF | data.unicef.org/open-data | Global child welfare data |
| Google Trends | trends.google.com | Search popularity over time |
| Kaggle | kaggle.com/datasets | Thousands of open datasets including WoWAH |
| Our World in Data | ourworldindata.org | Global development data |

**For our project specifically:**
- WoWAH: `kaggle.com/datasets/mylesoneill/warcraft-avatar-history`
- WoW Items: `kaggle.com/datasets/trolukovich/world-of-warcraft-items-dataset`

---

### Topic 6: Data Ethics and Data Bias

This is one of the most important topics in modern data science.

---

#### Data Ethics

**What it means:** Using data in a way that is fair, honest, and doesn't cause harm.

Even if something is technically possible with data, it might be unethical. Data ethics asks: **should we do this?**

Examples of ethical questions:
- Should Blizzard track your exact location through your device?
- Should a company sell your gaming behaviour data to advertisers without telling you?
- Should an AI decide who gets hired based on past hiring data that was biased?

**Regulations and frameworks:**
- **GDPR** (General Data Protection Regulation) — EU law, applies in Scotland. Covers how personal data is stored, processed, and shared. Gives people the "right to be forgotten".
- **Data Protection Act 2018** — UK version of GDPR
- **Computer Misuse Act 1990** — covers unauthorised access to data
- **Ethical OS** (ethicalos.org) — a framework for thinking through tech ethics
- **ICO** (Information Commissioner's Office) — UK regulator for data protection

---

#### Data Bias

**What it means:** When a dataset doesn't fairly represent everyone it's supposed to describe, leading to unfair or wrong conclusions.

Types of bias:

1. **Sampling Bias** — the data doesn't cover everyone
   - WoW Example: The WoWAH dataset only covers **Horde faction** on **one Taiwanese server**. If we used it to make conclusions about all WoW players globally, we'd be wrong — Alliance players and Western servers are completely missing.

2. **Selection Bias** — someone chose which data to include
   - Example: A survey about WoW that only asks guild masters — you'd get very different answers than if you asked all players.

3. **Confirmation Bias** — cherry-picking data that confirms what you already believe
   - Example: "Paladins are the best class" — you could cherry-pick only the top Paladins and ignore average ones to "prove" this.

4. **Historical Bias** — using old data that reflects past discrimination
   - Example: If an AI was trained on WoW data where female characters were statistically less likely to be in hardcore raiding guilds (for social reasons), the AI might predict that female characters are less skilled — which is wrong and biased.

**WoW Example — Real Bias in Our Dataset:**
The WoWAH dataset is biased in several ways:
- Only Horde faction (no Alliance data)
- Only one Taiwanese server (different culture/timezone/playstyle)
- Only characters that were online during data collection windows
- Started before WotLK launched — early data is from earlier patches

This doesn't make the dataset useless — it means we need to state these limitations when drawing conclusions.

---

## Outcome 2 — Data Science Techniques

### Topic 7: Structured vs Unstructured Data

---

#### Structured Data

**What it is:** Data organised in rows and columns — like a spreadsheet or database table. Every field has a defined type.

- Easy for computers to process
- Can be searched and sorted easily
- Examples: CSV files, SQL databases, Excel spreadsheets

**WoW Example (Structured):**
The WoWAH dataset is structured:
```
char_id | level | race    | class   | zone       | guild_id | timestamp
3421    | 72    | Human   | Paladin | Icecrown   | 445      | 2008-11-14
```
Every row is a character snapshot. Every column has a clear meaning.

The WoW Items dataset is also structured:
```
name            | type    | item_level | required_level | strength | agility
Shadowmourne    | Weapon  | 284        | 80             | 224      | 0
```

---

#### Unstructured Data

**What it is:** Data that doesn't have a predefined format. It's much harder to analyse without processing first.

- Examples: chat messages, forum posts, images, voice recordings, videos
- Takes up ~80% of all data in the world
- Requires **Natural Language Processing (NLP)** or **Computer Vision** to analyse

**WoW Example (Unstructured):**
- In-game chat logs: "lf2m for VoA25, need healer and tank pst" — this is a sentence, not a structured field
- Forum posts on WoW forums complaining about class balance
- Screenshots of boss encounters
- Voice recordings from Discord/Ventrilo raids

To analyse these, you'd need to convert them into structured data first (e.g., detecting if a chat message is looking-for-group or toxic).

---

#### Two Data Types You Should Know

**1. Integer (Whole Number)**
- What: A number without decimal places
- Used for: level (1–80), guild_id, character_id, number of deaths
- WoW Example: `level = 72`, `char_id = 3421`

**2. String (Text)**
- What: A sequence of characters — letters, numbers, spaces, symbols
- Used for: player names, zone names, class names, chat messages
- WoW Example: `race = "Blood Elf"`, `zone = "Storm Peaks"`

Other data types: Float (decimal numbers), Boolean (true/false), DateTime (date and time combined)

---

### Topic 8: Data Capture, Cleaning, Transformation, and Modelling

---

#### A) Data Capture

**What it is:** The process of collecting data and getting it into a system.

Methods of data capture:
- **Automated logging** — servers record every event automatically
- **Surveys and forms** — users fill in data manually
- **Scraping** — software pulls data from websites
- **APIs** — software requests data from another service
- **Sensors/IoT** — devices record physical measurements

**WoW Example:**
Blizzard's servers automatically log every player action — every kill, every item pickup, every auction, every chat message. This is automated data capture.

The WoWAH dataset was captured by researchers who queried the WoW server API every 10 minutes to record which characters were online and what zone/level they were at.

Problems with data capture:
- Missing data if the server went down
- Characters only captured if online at query time
- Timezone issues with timestamps

---

#### B) Data Cleaning

**What it is:** Finding and fixing problems in the dataset before analysis. Also called **data wrangling** or **data munging**.

Common problems to fix:
- **Missing values** — blank cells (`NaN`, `NULL`, empty string)
- **Duplicates** — same row appearing twice
- **Outliers** — values that are impossibly high or low
- **Inconsistent formatting** — "Blood Elf" vs "blood elf" vs "BloodElf"
- **Wrong data types** — level stored as text instead of number

**WoW Example — WoWAH Cleaning:**
- Some characters have `guild_id = 0` — this means they're guildless. Is it missing data or a valid state? Need to decide before analysis.
- Some level values might be `0` — data collection error (character was logging in/out mid-query)
- Zone names might have different spellings depending on server locale
- Timestamps need to be converted to proper datetime format

**WoW Example — Items Dataset Cleaning:**
- Some items have no stats (stat columns are blank) — e.g., cosmetic items
- Items with `required_level = 0` might be grey (trash) items
- Duplicate item entries if the scraper ran twice
- Some category names might be inconsistent ("Two-Hand" vs "Two-Handed")

---

#### C) Data Transformation

**What it is:** Converting data from one format/shape into another to make it more useful for analysis.

Types of transformation:
- **Normalisation** — scaling numeric values to a 0-1 range
- **Aggregation** — summarising many rows into one (e.g., average level per class)
- **Encoding** — converting text categories to numbers (e.g., "Paladin" = 1, "Warrior" = 2)
- **Feature engineering** — creating new columns from existing ones
- **Filtering** — keeping only the rows you need

**WoW Example:**
From the WoWAH dataset, we can transform:
- **Aggregate** all rows per character to find their max level reached
- **Create a new column** `is_max_level` (True if level = 80)
- **Encode** class names to numbers for ML models
- **Filter** to only characters who reached level 70+ (to focus on dedicated players)
- **Pivot** data to show "number of players per zone per week"

---

#### D) Data Modelling

**What it is:** Building a mathematical model that represents patterns in the data, usually to make predictions.

Types of models:
- **Linear Regression** — predict a number (e.g., how many days to reach level 80?)
- **Classification** — predict a category (e.g., will this player quit or stay?)
- **Clustering** — group similar data together (e.g., find player archetypes — casual vs hardcore)
- **Trend analysis** — find patterns over time (e.g., player numbers by month)

**WoW Example:**
Using the WoWAH dataset:
- **Regression model:** "Predict how many more days a character needs to reach level 80 based on current level and class"
- **Classification model:** "Based on zone history and level progression, predict if a player is a bot (gold farmer) or a genuine player"
- **Clustering:** "Group players into: casual (low level, few sessions), mid-core, hardcore (level 80, daily login)"

---

### Topic 9: Data Management and Data Security

---

#### Data Management

**What it is:** The practices and processes for storing, organising, maintaining, and controlling data throughout its lifecycle.

Key concepts:
- **Data storage** — where data lives (databases, cloud, files)
- **Data access control** — who can see what data
- **Data retention** — how long data is kept before deletion
- **Data backup** — copies of data in case of loss
- **Data governance** — rules and policies about data use

**WoW Example:**
Blizzard manages data for millions of players:
- Character data stored in distributed databases
- Different departments (billing, development, support) have different access levels
- GDPR requires them to delete personal data when requested
- Backups mean if a server fails, no character progress is lost
- Policies govern what data can be shared with third parties

---

#### Data Security

**What it is:** Protecting data from unauthorised access, theft, corruption, or loss.

Key techniques:
- **Encryption** — scrambling data so only authorised people can read it
  - Example: passwords are stored as hashed values, not plain text
  - WoW uses SSL/TLS to encrypt data between your computer and Blizzard's servers

- **Authentication** — verifying who is trying to access data
  - WoW: username + password (+ authenticator for 2FA)

- **Authorisation** — controlling what authenticated users can do
  - A GM (Game Master) can see your account but can't change your password

- **Firewalls** — blocking unauthorised network traffic
  - Blizzard's servers sit behind firewalls to stop DDoS attacks

- **Intrusion Detection Systems (IDS)** — monitoring for suspicious activity
  - If someone tries 10,000 different passwords on WoW accounts, IDS flags it

- **Data anonymisation** — removing personal identifiers from data
  - WoWAH dataset: character IDs are anonymised — you can't identify real players

- **Least Privilege Principle** — give users only the access they need, nothing more

---

### Topic 10: Statistical Functions

Statistics are the mathematical backbone of data science. Here are the most important ones:

---

#### Mean (Average)

**What it does:** Adds up all values, then divides by how many there are.

Formula: `Mean = Sum of values ÷ Number of values`

**WoW Example:**
Average character level in the WoWAH dataset:
- Add up all character levels: 3,421 + 52 + 71 + ... = some big number
- Divide by number of characters (91,065)
- Result: "The average character level is 46.3"

**When to use:** Good for normally distributed data (bell curve).
**Limitation:** Affected by extreme outliers. If one character somehow has level 1000, the mean gets skewed.

---

#### Median

**What it does:** Sorts all values and finds the middle one.

**WoW Example:**
If you sort all character levels from lowest to highest, the median is the level right in the middle. Unlike the mean, it's not affected by outliers.

**When to use:** Better than mean when data is skewed. Median income is always reported instead of mean income because a few billionaires inflate the mean.

---

#### Mode

**What it does:** Finds the value that appears most often.

**WoW Example:**
The mode of character class in WoWAH would be whichever class has the most characters. If there are 15,000 Paladins and only 8,000 Shamans, the mode is "Paladin".

---

#### Standard Deviation

**What it does:** Measures how spread out the values are from the mean.

- Low standard deviation = values clustered close to the mean
- High standard deviation = values spread widely

**WoW Example:**
Player levels might have a high standard deviation because levels range from 1 to 80. Item level in heroic ICC gear might have a low standard deviation because most pieces are between 251 and 271.

---

#### Min / Max / Range

- **Min:** Lowest value (`min level = 1`)
- **Max:** Highest value (`max level = 80`)
- **Range:** Max - Min (`range = 79`)

---

#### Percentiles

**What it does:** Shows what percentage of values fall below a given point.

**WoW Example:**
"A character in the 90th percentile for DPS is higher than 90% of all players" — this is how Warcraft Logs ranks players.

---

### Topic 11: Data Visualisation, Dashboards, and Data Storytelling

---

#### A) Data Visualisation

**What it is:** Representing data as charts, graphs, maps, or other visual formats so patterns become obvious at a glance.

Common chart types and when to use them:

| Chart Type | Best Used For | WoW Example |
|---|---|---|
| Bar Chart | Comparing categories | Number of players per class |
| Line Chart | Trends over time | Player count by month during WotLK |
| Pie Chart | Proportions of a whole | % of each race in the dataset |
| Scatter Plot | Relationship between two numbers | Level vs. guild membership size |
| Histogram | Distribution of one number | Distribution of character levels |
| Heatmap | Patterns across two categories | Activity by hour of day and day of week |
| Box Plot | Showing spread and outliers | Level distribution per class |

**Why it matters:** Humans are visual creatures. A table of 91,000 rows means nothing at a glance. A bar chart showing "Blood Elves are 25% of all characters" is instantly understandable.

---

#### B) Data Dashboards

**What it is:** A collection of visualisations on one screen, giving a complete overview of key metrics. Like a car dashboard — you see speed, fuel, temperature all at once.

A good dashboard:
- Shows the most important information first
- Updates dynamically (interactive)
- Allows filtering (e.g., "show me only level 80 characters")
- Is easy to navigate
- Doesn't overwhelm with too much information

**Interactive dashboards** let the user:
- Filter by date, category, region
- Drill down into specific data
- Toggle between chart types
- Export specific views

**WoW Example:**
Our Assessment 2 dashboard might have:
- Dropdown: Select a character class
- Chart 1 (Bar): Average levelling time per class (filtered by selected class)
- Chart 2 (Line): Player count trend over WotLK launch period
- Chart 3 (Pie): Race distribution for selected class
- Filter: Date range slider

**Tools for interactive dashboards:**
- **Excel / Google Sheets** — Pivot tables + slicers = interactive dashboard
- **Tableau Public** — professional, free for public data
- **Power BI** — Microsoft's dashboard tool
- **Python + Plotly Dash** — coded dashboards
- **Google Looker Studio** — free, web-based

---

#### C) Data Storytelling

**What it is:** Using data, visuals, and narrative together to tell a compelling story that leads to action.

The three pillars of data storytelling:
1. **Data** — the facts and analysis
2. **Visuals** — charts that make the data clear
3. **Narrative** — the story that explains what it means and why it matters

A data story answers: What happened? Why did it happen? What should we do about it?

**WoW Example — A Data Story:**

> *"When Wrath of the Lich King launched in November 2008, we saw a 34% increase in active characters within the first two weeks. Blood Elf Paladins showed the steepest levelling curve, reaching level 80 on average 6 days faster than the next fastest class (Death Knights — the new hero class). Interestingly, characters in guilds levelled 22% faster than solo players. This suggests that social features drive engagement — and that Death Knights, despite being designed as a power class, may need balance adjustments."*

That's a data story — it has facts, context, and a recommendation.

---

## Outcome 3 — Analyse a Dataset to Make Predictions

### What Analysis Actually Looks Like (Step by Step)

**Using our datasets: WoWAH + WoW Items**

#### Step 1: Load and Explore
- Open the CSV in Excel or Python
- Check how many rows and columns
- Look at the first 10 rows
- Check data types for each column

#### Step 2: Clean
- Remove duplicates
- Handle missing values (delete row, or fill with mean/median)
- Fix inconsistent text (standardise race/class names)
- Convert columns to correct types (timestamps to datetime)

#### Step 3: Explore (EDA — Exploratory Data Analysis)
- What's the distribution of character levels? (Histogram)
- Which class is most popular? (Bar chart)
- How did player count change over WotLK launch? (Line chart)
- What's the correlation between item level and required level? (Scatter plot)

#### Step 4: Analyse and Predict
- Can we predict a character's final level based on their class and race?
- Can we predict an item's worth based on its stats?
- Which zones were most populated at which time periods?

#### Step 5: Visualise and Present
- Create a dashboard with 3+ charts
- Tell the story of what the data shows
- State limitations and caveats

---

## Quick Reference — Key Terms Glossary

| Term | Simple Definition |
|---|---|
| Big Data | Data too large for normal tools (Volume, Velocity, Variety) |
| Machine Learning | Software that learns from data without explicit programming |
| AI | Software that can reason and adapt, writing its own rules |
| Data Science | Combining CS + Stats + Domain Knowledge to extract insights from data |
| PPDAC | Problem, Plan, Data, Analysis, Conclusion — the data science cycle |
| Domain Expert | Someone who knows the subject but not necessarily data science |
| Descriptive Analytics | Analysing past data to describe what happened |
| Predictive Analytics | Using past data to forecast future events |
| Open Data | Data anyone can freely access, use, and share |
| Structured Data | Data in rows and columns (spreadsheet/database format) |
| Unstructured Data | Data without fixed format (text, images, audio) |
| Data Cleaning | Fixing errors, missing values, and inconsistencies in data |
| Data Transformation | Converting data to a more useful format |
| Data Modelling | Building mathematical models to represent patterns in data |
| Data Ethics | Using data in a fair, honest, and non-harmful way |
| Data Bias | When data doesn't fairly represent everyone it describes |
| GDPR | EU/UK law governing personal data rights and protection |
| Mean | Sum ÷ Count |
| Median | Middle value when data is sorted |
| Mode | Most frequently occurring value |
| Standard Deviation | How spread out values are from the mean |
| Dashboard | Multiple visualisations on one screen for overview |
| Data Storytelling | Using data + visuals + narrative to communicate insights |
| Data Anonymisation | Removing personal identifiers from data |
| Encryption | Scrambling data so only authorised parties can read it |
