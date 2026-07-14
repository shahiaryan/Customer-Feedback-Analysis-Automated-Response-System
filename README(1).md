# E-Commerce Customer Review Analysis & Automated Outreach

## Project Overview

This project analyzes customer reviews from a women's clothing
e-commerce dataset to identify critical customer feedback and automate
personalized customer support responses.

The solution uses Python and Pandas for data cleaning and rule-based
review analysis. It also uses the Google Gemini API to generate short,
personalized, and empathetic apology emails for selected critical
reviews.

## Project Objective

The main objectives of this project are:

-   Clean and prepare customer review data.
-   Filter critical reviews using customer ratings.
-   Identify the most common complaint keywords without using Machine
    Learning.
-   Select three critical and detailed negative reviews.
-   Use Generative AI to automatically draft personalized customer
    support apology emails.

## Dataset

The project uses the `Womens Clothing E-Commerce Reviews.csv` dataset.

Important columns used in the analysis include:

-   `Review Text` - Written customer feedback.
-   `Rating` - Customer rating from 1 to 5 stars.
-   `Title` - Review title.
-   Product category-related columns such as `Division Name`,
    `Department Name`, and `Class Name`.

## Project Approach

### Task 1: Data Wrangling and Cleaning

The dataset is loaded using Pandas and inspected for shape, column
names, data types, duplicate records, and missing values.

The following cleaning steps are performed:

-   Renamed the unnamed index column to `Id`.
-   Checked duplicate records.
-   Identified missing values and calculated their percentages.
-   Filled missing review titles with `No Title`.
-   Filled missing review text with `No Review`.
-   Filled missing categorical values using the mode of the respective
    columns.
-   Standardized review text by converting it to lowercase.
-   Removed special characters from review text.

### Task 2: Rule-Based Filtering and Complaint Insights

Critical reviews are identified using a rule-based approach. Reviews
with ratings of 1 or 2 stars are treated as critical reviews.

The critical review text is processed by:

-   Converting text to lowercase.
-   Removing special characters.
-   Splitting review text into individual words.
-   Removing common stop words.
-   Counting word frequencies using `collections.Counter`.

A manually defined complaint keyword list is used to identify
complaint-related terms in the critical reviews. The
`complaint_keyword_counts()` function counts how many critical reviews
mention each complaint keyword.

The analysis identified **small, large, and disappointed** among the top
complaint keywords, indicating that sizing and customer dissatisfaction
are major concerns in the critical reviews.

### Task 3: Automated Outreach Using Generative AI

For automated customer outreach, only 1-star reviews are considered for
the final selection of the most critical cases.

The reviews are ranked by review length, and the three most detailed
1-star reviews are selected.

Each selected review is passed to the Google Gemini API using a Python
REST API request. Gemini is prompted to act as a professional Customer
Support Agent and generate a response that:

-   Addresses the specific customer complaint.
-   Apologizes sincerely.
-   Shows empathy.
-   Offers a simple resolution.
-   Remains short and professional.
-   Does not invent a customer or product name.

The API output is limited using `maxOutputTokens`, and retry logic with
exponential backoff is included to handle temporary `503 UNAVAILABLE`
errors.

The notebook displays the three AI-generated apology emails as final
output artifacts.

## Technologies and Libraries Used

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   `collections.Counter`
-   Requests
-   Google Gemini REST API
-   Jupyter Notebook

## How to Run the Project

1.  Download or clone the project files.
2.  Keep the dataset `Womens Clothing E-Commerce Reviews.csv` in the
    same folder as the Jupyter Notebook.
3.  Open `E-Com_Review_Analysis.ipynb` in Jupyter Notebook or
    JupyterLab.
4.  Install the required Python libraries if necessary:

``` bash
pip install pandas numpy matplotlib seaborn requests
```

5.  Create a Gemini API key using Google AI Studio.
6.  Supply the API key securely before running the Generative AI
    section.

Recommended approach:

``` python
import os

api_key = os.getenv("GEMINI_API_KEY")
```

Set the `GEMINI_API_KEY` environment variable in your local environment
before running the notebook.

7.  Run all notebook cells in sequence from top to bottom.
8.  Review the complaint keyword insights and the three generated
    customer support emails.

## API Key Security

Do not upload or commit a real Gemini API key to GitHub or include it
directly in a public notebook.

Use an environment variable such as `GEMINI_API_KEY` to provide the API
key securely.

If an API key has already been exposed publicly, revoke or rotate it and
create a new key.

## Output Artifacts

The Jupyter Notebook includes:

-   Critical review filtering results.
-   Common word frequency analysis.
-   Top complaint keyword insights.
-   Three selected critical and detailed 1-star reviews.
-   Three AI-generated personalized and empathetic apology emails.

## Conclusion

This project demonstrates how Python-based rule logic can identify
urgent negative customer feedback without using Machine Learning.
Complaint keyword frequency provides useful customer feedback insights,
while Generative AI helps automate personalized and empathetic customer
support responses for critical cases.
