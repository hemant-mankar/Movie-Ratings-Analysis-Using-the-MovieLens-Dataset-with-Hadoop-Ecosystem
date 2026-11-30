# Movie-Ratings-Analysis-Using-the-MovieLens-Dataset-with-Hadoop-Ecosystem

## 📌 Project Overview

This project focuses on analyzing movie ratings using the **MovieLens Dataset** and the Hadoop Ecosystem. It demonstrates how Big Data technologies can process and analyze large volumes of movie-rating data using distributed computing.

The main objective is to calculate the average rating of each movie and identify useful insights such as top-rated movies, most-rated movies, rating distribution, genre popularity, and user activity.

## 🎯 Project Objectives

- Process the MovieLens dataset using Hadoop.
- Calculate average ratings for individual movies.
- Perform distributed data processing using Hadoop MapReduce.
- Analyze movie ratings using Hive, Pig, and Apache Spark.
- Identify top-rated and most-rated movies.
- Visualize and interpret analytical results.

## 📂 Dataset Description

**Dataset:** MovieLens Latest Dataset

Dataset information (as documented in the project):

- Dataset size: Approximately 1 MB
- 100,000 movie ratings
- Approximately 9,000 movies
- 600 users
- 3,600 tag applications
- Last updated: September 2018

The dataset contains movie information, user ratings, and tags.

Dataset source: https://grouplens.org/datasets/movielens/

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Hadoop HDFS | Distributed data storage |
| Hadoop MapReduce | Parallel data processing |
| Apache Hive | SQL-based data analysis |
| Apache Pig | ETL and data transformation |
| Apache Spark | Fast in-memory data processing |
| Python | Data visualization and analysis |

## ⚙️ Project Workflow

1. **Data Collection:** Obtain the MovieLens dataset containing movie information and user ratings.
2. **Data Ingestion:** Upload CSV files such as `movies.csv`, `ratings.csv`, and `tags.csv`.
3. **Data Storage:** Store the dataset in Hadoop Distributed File System (HDFS).
4. **Data Processing:** Apply Hadoop MapReduce for distributed processing and rating aggregation.
5. **Data Analysis:** Use Hive and Pig to perform analytical queries and transformations.
6. **Advanced Analytics:** Use Apache Spark DataFrames for faster data processing.
7. **Visualization:** Generate charts and graphs to understand movie ratings and user activity.

## 📊 Analysis Performed

The project includes the following analytical tasks:

- Top 10 highest-rated movies (minimum 50 ratings).
- Top 10 most-rated movies.
- Movie rating distribution.
- Most active users.
- Genre-wise rating counts.
- Average movie ratings.
- User rating activity distribution.

## 📈 Key Results and Insights

- Successfully developed and executed a Hadoop MapReduce application for movie-rating analysis.
- Calculated average ratings for movies using MovieLens data.
- Identified highly rated movies, including *The Shawshank Redemption*, *The Godfather*, and *Fight Club*.
- Analyzed the most-rated movies and user rating patterns.
- Generated rating distribution histograms and analytical visualizations.
- Explored distributed data processing using Hadoop and Apache Spark.

## 🏗️ Hadoop Ecosystem Architecture

The project follows this general processing flow:

```text
       MovieLens Dataset
               |
               v
         Data Ingestion
               |
               v
          Hadoop HDFS
               |
       +-------+-------+
       |       |       |
       v       v       v
   MapReduce  Hive    Pig
       |       |       |
       +-------+-------+
               |
               v
         Apache Spark
               |
               v
       Data Analysis
               |
               v
     Results & Visualization
```

## 🚀 Future Scope

- Develop an advanced movie recommendation system.
- Implement predictive analytics for movie ratings.
- Analyze user preferences and movie genres.
- Explore real-time movie-rating analysis.
- Improve processing efficiency using distributed computing.

## 👨‍💻 Team Members

This project was completed as a group project at **MIT Academy of Engineering, Pune**.

1. Hemant Madhav Mankar
2. Swastik Paratkar
3. Aniket Shelke
4. Ajay Shinde

**Project Guide:** Dr. Kanchan Dhote

## 🎓 Project Details

- **Domain:** Big Data Analytics
- **Project Type:** Academic Group Project
- **Institution:** MIT Academy of Engineering, Pune

## 🙌 Acknowledgement

We sincerely thank our project guide, Dr. Kanchan Dhote, and MIT Academy of Engineering for their guidance and support throughout this project.

---

⭐ If you find this project interesting, feel free to explore the repository!
