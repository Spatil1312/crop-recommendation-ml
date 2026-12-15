# crop-recommendation-ml
Machine learning model that recommends the best crop from soil nutrients and climate. 5 models compared; Random Forest reached 99.5% accuracy. Python, scikit-learn.
# Crop Recommendation System using Machine Learning

By Sanika Kishorkumar Patil  
[LinkedIn](https://www.linkedin.com/in/sanika-patil2002)

## Why I did this project

During my B.Sc. in Agriculture, especially during my rural work experience, I noticed that most farmers choose their crops the way their parents did, or based on what the neighbour planted last season. Many farmers have soil test results, but they don't really use them, because turning a list of numbers like N, P and K into a decision isn't easy.

So I asked myself a simple question: can machine learning look at a field's soil and weather and suggest which crop fits best?

It was also a good chance to use what I learned for my Azure AI and AWS Machine Learning certifications on a problem I actually understand.

## The data I used

I used the Crop Recommendation Dataset, a public dataset on Kaggle built from Indian data on rainfall, climate and fertiliser needs.

It has 2,200 records and covers 22 crops, with exactly 100 records for each crop. Each record has seven inputs:

- Nitrogen (N), phosphorus (P) and potassium (K) in the soil
- Soil pH
- Temperature
- Humidity
- Rainfall

The crops are: apple, banana, blackgram, chickpea, coconut, coffee, cotton, grapes, jute, kidney beans, lentil, maize, mango, moth beans, mungbean, muskmelon, orange, papaya, pigeon peas, pomegranate, rice and watermelon.

The data was very clean, with no missing values and no duplicates. One thing I noticed straight away is that every crop has exactly 100 records. That's convenient for training, but real farm data is never this tidy. I come back to this later, because it affects how much we can trust the final accuracy.

## What I noticed before building any model

Before training anything, I looked at how the crops differ.

Water was the clearest difference. Rice needs the most rainfall in this data (about 236 mm), followed by coconut and jute. Muskmelon (about 25 mm), lentil and mungbean need the least. After seeing this, I guessed rainfall would be the most important input for the model, and I turned out to be right.

Soil nutrients also split the crops into groups. Apple and grapes need very high phosphorus and potassium (around 134 and 200 kg/ha), while cotton needs a lot of nitrogen (around 118 kg/ha). Phosphorus and potassium tend to go up and down together, but the other inputs are fairly independent, so each one gives the model something new.

## How I built the model

1. I checked the data for missing values, duplicates and balance between crops.
2. I kept 20% of the data (440 records) aside as a test set. The model never sees these while learning, so they show how it would do on new fields.
3. I scaled the inputs for the models that need it.
4. I trained five different models: Logistic Regression, K-Nearest Neighbours, Decision Tree, Naive Bayes and Random Forest.
5. I tested each model five times on different parts of the training data (cross-validation), to make sure the results weren't just luck.
6. I measured accuracy, precision, recall and F1-score, and looked at a confusion matrix to see exactly where the mistakes were.

Tools: Python, scikit-learn, pandas and matplotlib.

## Results

Here's how the five models did on the test set:

- Random Forest: 99.5% (cross-validation 99.4%)
- Naive Bayes: 99.5% (cross-validation 99.5%)
- Decision Tree: 98.0% (cross-validation 98.5%)
- K-Nearest Neighbours: 98.0% (cross-validation 96.5%)
- Logistic Regression: 97.3% (cross-validation 96.8%)

Random Forest and Naive Bayes tied at the top. I chose Random Forest because it was just as stable, handles complex patterns well and, most importantly for me, can show which inputs drove each decision. That makes it much easier to explain to a farmer or a business manager.

Out of 440 test records, the Random Forest got only 2 wrong. One rice field was predicted as jute, and one blackgram field was predicted as maize. Both of these pairs need similar soil and weather, so as someone with an agriculture background, these are the kind of mistakes I'd expect, not random errors. Every crop scored 0.97 or higher on F1-score.

## What drives the recommendation

The model relies most on climate:

- Rainfall: 22.0%
- Humidity: 21.7%
- Potassium: 18.1%
- Phosphorus: 15.1%
- Nitrogen: 10.3%
- Temperature: 7.5%
- Soil pH: 5.2%

Soil pH matters least, which makes sense, because most of these crops grow well between pH 6 and 7.

## Charts

**Rainfall need by crop**

![Rainfall need by crop](images/p2_rain_by_crop.png)

**Soil nutrients by crop**

![Soil nutrients by crop](images/p2_npk.png)

**Model comparison**

![Model comparison](images/p2_models.png)

**Confusion matrix**

![Confusion matrix](images/p2_confusion.png)

**Feature importance**

![Feature importance](images/p2_importance.png)

## Trying it out

I tested the model with a few example fields. Instead of giving one answer, it gives the top crops with a confidence score. For example:

- High rainfall and humidity with balanced nutrients: rice (94%), with jute as the second choice.
- Very high phosphorus and potassium with high humidity: apple (100%).
- High nitrogen, low potassium and low rainfall: cotton (98%).

Showing the confidence means the farmer or agronomist still makes the final decision, which is how it should be.

## How it could become a real tool

- A simple web app (for example with Streamlit) where a field officer enters soil test results and gets the top 3 crops.
- A cloud API on Azure Machine Learning or AWS SageMaker, so other farm apps can use it.
- Weather data filled in automatically from the farm's location, so the farmer only enters soil values.
- A link to Soil Health Card data, so recommendations come straight from a farmer's existing soil test.

This could help farmers and FPOs choose crops that suit their land, help agritech start-ups add crop advice to their apps, help seed and fertiliser companies suggest the right products, and help government extension services reach more farmers.

## Being honest about the limits

- 99.5% is higher than what you'd get in real life. The data is clean and perfectly balanced, so the crops are easy to tell apart. Real soil tests are messier, and I'd expect accuracy to drop.
- The best crop isn't only about soil and weather. Market prices, water access and costs matter just as much to a farmer.
- It only covers 22 crops. Big crops in Maharashtra like sugarcane, wheat and onion aren't included.

## What I would do next

- Test the model on real Soil Health Card data from Indian farms.
- Add sugarcane, wheat and onion, plus price data, so it can recommend the most profitable crop, not just the most suitable one.
- Publish a live demo and link it from my portfolio.

## What I learned

- A high score isn't the end of the story. Getting 99.5% made me ask why it was so easy, and the answer (very clean data) was more important than the number itself.
- Explaining a model builds trust. Being able to say "it chose rice mainly because of the high rainfall" is what makes a model useful in real life.
- Mistakes can tell you something. Knowing the crops helped me see that the model's few errors actually made sense.

## Source

Crop Recommendation Dataset (Atharva Ingle, Kaggle), compiled from Indian rainfall, climate and fertiliser data.

## Repository structure

```
crop-recommendation-ml/
├── README.md
├── requirements.txt
├── data/        # crop_recommendation.csv
├── src/         # analysis.py – data exploration, model training and charts
├── images/      # charts used in this README
└── report/      # full PDF report (Project2_Crop_Recommendation_ML.pdf)
```

## How to run it

```bash
pip install -r requirements.txt
python src/analysis.py data images
```

📄 **Full report with all charts:** [report/Project2_Crop_Recommendation_ML.pdf](report/Project2_Crop_Recommendation_ML.pdf)
