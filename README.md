# sentinic

A web app for sentiment analysis of product reviews. You pick a product, the app scrapes its reviews from Amazon, runs them through classifiers, and shows the results as charts: overall sentiment, sentiment over time, and the words that drive each sentiment.

## Status

A personal project built as a learning exercise. The classifiers are simple baselines, and their accuracy has not been measured against a held-out test set in this repository.

## How it works

1. Choose a product from the list, or paste an Amazon product URL.
2. The server queues a scraping job (Redis) and collects the reviews.
3. The text is cleaned: missing values are dropped, punctuation and stop words are removed, and the words are tokenised and lemmatised.
4. TF-IDF turns the text into features.
5. Classifiers predict 1 for positive and 0 for negative. The logistic regression and random forest models are stored as .p files and are produced by the Python code in the repository.
6. The predictions are sent to the browser over socket.io, and the client draws the charts.

## Stack

- Client: React (Create React App), Redux, and Firebase Authentication with Google sign-in
- Server: Node.js, Express, socket.io, and MongoDB with Mongoose
- Job queue: Redis
- Models: Python (scikit-learn style pipelines, see requirements.txt)

## Project layout

- client/: the React app
- index.js: the Express and socket.io server
- config/db.js: MongoDB connection
- queues/scraperQueue.js: the Redis scraping queue
- models/Review.js: the review schema
- logistic.py, logistic_regression.p and random_forest.p: the Python classifiers
- amazon_review.csv: sample review data

## Configuration

Copy .env.example to .env in the project root and to client/.env, then fill in the values. The client needs your own Firebase project settings. Do not commit the .env files.

## Running it

You need Node.js, MongoDB, Redis, and Python for the classifiers.

~~~
# server
cp .env.example .env
npm install
npm start

# client, in a second terminal
cd client
cp ../.env.example .env
npm install
npm start
~~~

The server listens on port 5000 by default. The client opens on port 3000.

## Notes

- Scraping Amazon may conflict with its terms of service. Use this only for personal study, and check the terms before you run it.
- The Firebase keys are read from client/.env, so they are not stored in the source.
