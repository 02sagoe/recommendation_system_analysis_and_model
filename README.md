# recommendation_system_analysis_and_model
This project aims at developing a recommendation system that utilizes historical user data to provide personalized recommendations, addressing various use cases such as product recommendations, content suggestions, and service optimization.

## Business Problem Statement

<b><i>How can our company leverage user interaction data, behavioral patterns, and preference history to build a personalized recommendation system that enhances user engagement, drives content discovery, and optimizes recommendations across e-commerce, media, and subscription services?</i></b>

## Business Questions

1. What is the percentage share of the number of transactions for movies made as agaisnt the movies added to cart but not paid ?

2. Who are the top 10 customers by highest number of transactions ?

3. What are the top 10 movies by highest number of transactions ?

4. What are the top 10 most viewed movies ?

5. Who are the top 10 visitors by number of views ?

6. Does a user with the Most Views tend to make a Transaction ?

7. What is the Trend of Transactions over time ?

8. What is the Trend of Views over time ?

9. How can we recommend items to users that they will be likely to purchase (Recommender System) ?


## Dataset Description

#### item_properties_part1.csv

`timestamp` : (numeric)

`itemid` : id number of the item (categorical)

`property` propety of the item (categorical): 

`value` : UNKNOWN (text)

#### item_properties_part2.csv

`timestamp` : (numeric)

`itemid` : id number of the item (categorical)

`property` propety of the item (categorical): 

`value` : UNKNOWN (text)

#### events.csv

`timestamp` : (numeric)

`visitorid` : id number of the visitor  (categorical)

`event` : view, addtocart, transaction (categorical)

`itemid` : id number of the item 

`transactionid` : id number of the transaction (numeric)

#### category_tree.csv

`categoryid` : id number of the category (categorical)

`parentid` : id number of the parent (categorical)


<b>Available datasets:</b>

<b>Link</b>: https://azubiafrica-my.sharepoint.com/personal/glen_anum_azubiafrica_org/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fglen%5Fanum%5Fazubiafrica%5Forg%2FDocuments%2FTMP&ga=1

##  Dataset Preview

#### item_properties_part1.csv

| timestamp | itemid | property | value |
| :---------| :------| :--------| :-----|
| 1433041200000 | 183478 | 561 | 769062 |
| 11439694000000 | 132256 | 976 | n26.400 1135780 |

#### item_properties_part2.csv

| timestamp | itemid | property | value |
| :---------| :------| :--------| :-----|
| 1433041200000 | 183478 | 561 | 769062 |
| 11439694000000 | 132256 | 976 | n26.400 1135780 |

#### events.csv

| timestamp | visitorid | event | itemid | transactionid |
| :---------| :---------| :-----| :------| :-------------|
| 1433221332117 | 257597 | view | 355908 | NaN |
| 1433224214164 | 992329 | view | 248676 | NaN |

#### category_tree.csv

| categoryid | parentid |
| :----------| :--------|
| 1016| 213 |
| 809 | 169 |

### Slide Deck

<b>Link</b>: https://docs.google.com/presentation/d/1BcuJFQaIwcs8nvShaJHn1UqhHlRHZfwaTgjBXi8uB4s/edit?usp=sharing

---

### Folder Structure (After Setup)

project/

├── .gitignore

├── LICENSE

├── requirements.txt ← Required Packages

├── item_properties_part1.csv ← properties (1) dataset

├── item_properties_part2.csv ← properties (2) dataset

├── events.csv ← events dataset

├── category_tree.csv ← category dataset

├── main.ipynb ← Data Notebook

└── README.md


## Getting Started:

### How to Run: Step-by-Step

#### Step 1: Clone this Remote Repository

```bash
git clone https://github.com/02sagoe/recommendation_system_analysis_and_model
```

#### Step 2: Change the Working Directory

```bash
cd recommendation_system_analysis_and_model
```

#### Step 3: Ensure `data.zip` File is Downloaded into this Directory (IMPORTANT)

#### Step 4: Ensure `data.zip` is Extracted into this Directory (IMPORTANT)

#### Step 4: Create a New Virtual Environment

```bash
virtualenv venv
```

#### Step 5: Activate your Virtual Environment

```bash
venv\scripts\activate
```

#### Step 6: Install the Required Packages using

```bash
pip install -r requirements.txt
```

#### Step 10: Open Notebook File and Interact with Cells in Order

* Use this notebook: python `main.ipynb`


### Questions?

If you have any questions about the implementation, want to improve the model, or need help deploying it, feel free to reach out!

Email: kbwsagoe@gmail.com

LinkedIn: https://www.linkedin.com/in/kbsagoe/