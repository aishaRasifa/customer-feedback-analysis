# Customer Feedback Analysis and Rating Prediction

This project analyzes customer reviews using Natural Language Processing (NLP) techniques to predict sentiment (positive, negative, neutral) and rating from textual feedback. It also extracts meaningful insights to understand customer satisfaction and pain points.

##  Features
- Sentiment classification (positive, negative, neutral)
- Rating prediction from review text
- TF-IDF vectorization
- Naive Bayes (sentiment classification)
- Logistic Regression (rating prediction)
- Feature importance analysis
- Business insights extraction from reviews

## Results
- Accuracy: ~65%
- Balanced performance across all sentiment classes
- Improved detection of negative and neutral reviews after handling class imbalance
- Consistent cross-validation performance

## Dataset
[Amazon Fine Food Reviews Dataset](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews)

## How to Run

1. Download the dataset from Kaggle  
2. Install required libraries:
3. Open the Jupyter Notebook  
4. Run all cells sequentially  

## Project Workflow

1. Data Cleaning and Preprocessing  
2. Sentiment Label Creation from Ratings  
3. Handling Class Imbalance (Balancing)  
4. TF-IDF Feature Extraction  
5. Model Training  
- Naive Bayes (Sentiment)  
- Logistic Regression (Rating)  
6. Model Evaluation (Accuracy, F1-score, Cross-validation)  
7. Feature Importance Analysis  
8. Business Insights Extraction  

## Models Used

- **Naive Bayes** → Sentiment Classification  
- **Logistic Regression** → Rating Prediction  

##  Visualizations
- Sentiment distribution (before and after balancing)  
- Confusion matrix  
- Top positive and negative words  

## Key Insights

- Positive reviews include words like *“excellent”, “perfect”, “love”*, indicating high customer satisfaction  
- Negative reviews include words like *“bad”, “waste”, “disappointed”*, highlighting customer pain points  
- Neutral reviews show mixed opinions and indicate areas for improvement  

## Challenges

- Class imbalance in dataset  
- Neutral sentiment classification difficulty  
- Presence of domain-specific common words  

## Future Improvements

- Use advanced models (e.g., deep learning)  
- Improve feature engineering using n-grams  
- Perform hyperparameter tuning  
- Deploy as a web application  

## Conclusion

This project demonstrates how machine learning and NLP techniques can be used to analyze customer feedback effectively. The model successfully predicts sentiment and ratings while providing meaningful insights into customer satisfaction and problem areas, enabling data-driven decision making.

## Technologies Used

- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib  