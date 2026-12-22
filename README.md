# Stitch Incoming: Notes from the Reaction-Video Economy

## Reaction Video Engagement Prediction Using Artificial Neural Networks

### Project Overview

This project explores the reaction-video economy by analysing YouTube reaction-video metadata and developing a machine-learning model to estimate audience engagement.

The objective is to understand how observable video characteristics, such as reaction category, video duration, title length, description length, tags, and upload timing, relate to engagement rates.

An Artificial Neural Network (ANN) is developed to predict engagement rates and support data-driven content-planning decisions.

The project was completed as part of an **AI for Managers** individual assignment.

---

## Business Problem

Content creators and digital media teams often make content-planning decisions without sufficient data-driven insights.

This project addresses the following business question:

**Can historical reaction-video metadata help estimate the engagement rate of an individual video before publication?**

The proposed solution aims to help content teams:
- Compare content ideas across reaction-video categories.
- Understand patterns in audience engagement.
- Explore the relationship between video characteristics and engagement.
- Make more informed content-planning decisions.
- Design data-driven experiments around publishing strategies.

The model is intended as a decision-support tool, not a predictor of viral success.

---

## Dataset

The dataset was collected from YouTube using the **YouTube Data API**.

| Dataset attribute | Details |
|---|---|
| Raw records | 3,370 |
| Final cleaned records | 2,990 |
| Original columns | 25 |
| Reaction categories | 6 |
| Duplicate Video IDs after cleaning | 0 |
| Data collection | December 2026 |

### Reaction Categories

- Music
- Movie
- Sports
- Gaming
- Comedy
- Viral

### Engagement Rate Calculation

The target variable is calculated as:

\[
Engagement\ Rate(\%) =
\frac{Likes + Comments}{Views}\times 100
\]

Since engagement rate is a continuous numerical variable, the problem is treated as a **supervised regression task**.

### Dataset Features

The final model uses eight predictor variables:

- `Reaction_Category`
- `Duration_Seconds`
- `Title_Length`
- `Description_Length`
- `Tags_Count`
- `Upload_Year`
- `Upload_Month`
- `Upload_Hour_UTC`

Views, Likes, and Comments were excluded from the predictors because they are used directly to calculate the target variable. This prevents target leakage.

---

## Project Workflow

The project follows these major stages:

1. **Data Collection:** Collect YouTube reaction-video metadata using the YouTube Data API.
2. **Data Reconciliation:** Combine two data collections and handle overlapping video records.
3. **Data Cleaning:** Handle missing values, invalid durations, duplicates, and data inconsistencies.
4. **Exploratory Data Analysis:** Examine category-wise engagement, engagement distribution, duration, upload timing, and correlations.
5. **Feature Engineering:** Select relevant predictors and prevent target leakage.
6. **Preprocessing:** Apply median imputation, standardisation, and one-hot encoding.
7. **Baseline Model:** Develop a Linear Regression model.
8. **Advanced AI Model:** Design and train an Artificial Neural Network.
9. **Model Evaluation:** Compare models using MAE, RMSE, and R².
10. **Managerial Insights:** Translate analytical findings into practical recommendations.

---

## Model Development

### 1. Linear Regression – Baseline Model

Linear Regression was implemented as the baseline to establish a reference point for evaluating the advanced model.

### 2. Artificial Neural Network – Advanced Model

A feed-forward Artificial Neural Network was developed using TensorFlow and Keras.

**Selected ANN architecture:**

```text
Input Layer (13 features)
        |
Dense Layer (64 neurons, ReLU)
        |
Dropout (0.20)
        |
Dense Layer (32 neurons, ReLU)
        |
Dense Layer (16 neurons, ReLU)
        |
Output Layer (1 neuron, Linear)
        |
Predicted Engagement Rate (%)
```

**Training configuration:**
- Optimiser: Adam
- Learning rate: 0.001
- Loss function: Mean Squared Error (MSE)
- Evaluation metric: Mean Absolute Error (MAE)
- Batch size: 32
- Maximum epochs: 150
- Early stopping: Patience of 15 epochs
- Train/test split: Channel-grouped 80:20 hold-out

The channel-grouped split ensures that videos from the same channel do not appear in both training and test sets, providing a more rigorous assessment of generalisation to unseen channels.

### 3. Model Refinement

A refined ANN architecture incorporating additional regularisation through L2 penalties and dropout was also tested.

The original ANN performed slightly better on the selected test set and was retained as the final model.

---

## Model Evaluation

The models were evaluated on the same test set of 581 videos from 323 unseen channels.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 1.3756 | 1.8585 | 0.0628 |
| Original ANN | **1.2888** | **1.7963** | **0.1245** |
| Refined ANN | 1.2933 | 1.8088 | 0.1123 |

### Key Evaluation Findings

- The original ANN achieved the best performance among the three tested models.
- MAE improved from 1.3756 to 1.2888 percentage points compared with Linear Regression.
- The selected ANN achieved an R² of 0.1245.
- The model explains approximately 12.45% of the variation in test-set engagement rates.
- Predictions tend to move towards the middle range, resulting in underprediction of some exceptionally high-engagement videos.
- Model errors differ across reaction categories.

The results demonstrate a modest improvement over the baseline, while also highlighting the limitations of predicting engagement using metadata alone.

---

## Key Exploratory and Managerial Insights

1. **Category differences:** Music and Gaming recorded the highest average engagement rates in the cleaned dataset.
2. **Duration:** Video duration showed a weak linear relationship with engagement.
3. **Upload timing:** Engagement varied across upload hours, but the findings do not establish a universally optimal publishing time.
4. **Channel size:** Subscriber count had a very weak correlation with engagement rate.
5. **Category-wise model performance:** Sports recorded the lowest test MAE, while Gaming recorded the highest.
6. **Model limitations:** Metadata alone does not explain most of the variation in engagement.

### Managerial Recommendations

- Use category-level engagement patterns as hypotheses for content planning rather than fixed rules.
- Conduct controlled publishing-time experiments using individual channel analytics.
- Avoid assuming that a large subscriber base guarantees higher engagement.
- Use model predictions as supplementary decision support.
- Monitor prediction errors across categories.
- Standardise engagement measurement windows in future data collection.
- Retain human oversight in all content-planning decisions.

---

## Technology Stack

- **Programming Language:** Python
- **Development Environment:** Google Colab
- **Data Manipulation:** Pandas, NumPy
- **Data Visualisation:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Deep Learning:** TensorFlow, Keras
- **Data Source:** YouTube Data API

---

## Repository Structure

```text
Reaction-Video-Engagement-Prediction/
│
├── Reaction_Video.ipynb
│   └── Executed Google Colab notebook
│
├── Final_Reaction_Video_Dataset.csv
│   └── Cleaned analytical dataset
│
├── Final_Model_Comparison.csv
│   └── Model evaluation comparison
│
├── Stitch_Incoming_Final_Consulting_Report.pdf
│   └── Final project report
│
├── Stitch_Incoming_Academic_Poster.pdf
│   └── Academic project poster
│
└── README.md
    └── Project documentation
```

*Update the filenames in this structure to match the files actually uploaded to your repository.*

---

## Limitations and Future Scope

### Limitations

- The dataset represents a sample of YouTube reaction videos and may not represent all creators or platforms.
- Videos were observed at different ages, and engagement was not measured over a common time window.
- Complete-case cleaning may have introduced category-level selection bias.
- The model was evaluated using one channel-grouped split and one random seed.
- The ANN has limited explanatory power, with an R² of 0.1245.
- The model does not establish causal relationships between video metadata and engagement.

### Future Scope

- Collect engagement metrics at standardised time intervals, such as the first seven days after publication.
- Incorporate additional features such as title sentiment and thumbnail characteristics, subject to data availability.
- Explore alternative model families and cross-validation strategies.
- Improve generalisation through more diverse and representative data.
- Develop a dashboard for monitoring predicted and actual engagement.
- Track model performance over time and retrain when necessary.

---

## Responsible AI Considerations

- Use publicly available data in accordance with YouTube API terms and policies.
- Avoid collecting or using private audience information without appropriate consent and safeguards.
- Monitor category-wise performance to identify uneven prediction errors.
- Clearly communicate model limitations and prediction uncertainty.
- Retain human oversight rather than allowing predictions to determine publishing decisions automatically.
- Do not interpret engagement predictions as evidence of causation or guaranteed viral success.

---

## References

1. [YouTube Data API – Videos: List](https://developers.google.com/youtube/v3/docs/videos/list)
2. [YouTube Data API Reference](https://developers.google.com/youtube/v3)
3. [YouTube API Services Terms of Service](https://developers.google.com/youtube/terms)
4. [Google Colab](https://colab.research.google.com/)
5. [Scikit-learn Documentation](https://scikit-learn.org/stable/)
6. [TensorFlow Documentation](https://www.tensorflow.org/)

---

## AI Tools Disclosure

ChatGPT was used as a support tool for conceptual clarification, coding and debugging assistance, interpretation of analytical outputs, and report documentation.

Data cleaning, model implementation, training, testing, and evaluation were performed in the Google Colab notebook. AI-assisted suggestions and interpretations were critically reviewed against the executed notebook outputs.

No generative AI model was integrated into the engagement prediction pipeline.

---

## Project Outcome

The project demonstrates an end-to-end application of data analytics and Artificial Intelligence to a real-world digital content management problem.

Although the ANN provides a modest improvement over the Linear Regression baseline, its limited predictive power reinforces the importance of data quality, careful validation, responsible AI use, and human judgement in managerial decision-making.
