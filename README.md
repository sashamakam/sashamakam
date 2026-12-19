# Hi, I’m Sasha Makam

I study Computer Science at MIT Manipal and co-lead the OpenAI Student Collective on campus. I build machine learning projects and tools my classmates can use, from a study room for exam season to a resale catalogue for campus.

## Projects to start with

### [SecureRAG](https://github.com/sashamakam/SecureRAG) · Who gets to see a search result?

A FastAPI backend authenticates the caller, applies tenant and access rules in Qdrant, and checks each chunk before passing context to a local language model. I compared unrestricted search with permission-filtered retrieval on seven synthetic queries.

| Retrieval check | Unrestricted | Filtered |
| --- | ---: | ---: |
| Unauthorized chunks returned | 23 of 35 | 0 of 23 |
| Answerable queries with the expected document in the top five | 6 of 6 | 6 of 6 |

This small experiment measures retrieval. The interface and broader evaluation are in progress.

[Read the policy](https://github.com/sashamakam/SecureRAG/blob/main/app/access_control.py) · [Inspect the results](https://github.com/sashamakam/SecureRAG/blob/main/results/retrieval.csv)

### [Exoplanet Finder](https://github.com/sashamakam/exoplanet-finder) · Which Kepler signals deserve a closer look?

A gradient-boosted model ranks signals using orbital period, transit duration and depth. With stars kept separate between training and validation, it reached **0.9494 validation ROC-AUC** on 1,569 signals from 987 held-out stars.

[Explore the notebook](https://github.com/sashamakam/exoplanet-finder/blob/main/baseline_classifier.ipynb) · [See a folded light curve](https://github.com/sashamakam/exoplanet-finder/blob/main/results/folded-transit.png)

### [recloset](https://github.com/sashamakam/the_closet_club) · A campus resale catalogue

Students can post clothes with photos, manage a listing through a private link and arrange pickup on WhatsApp. The React client works with a local FastAPI and SQLite backend or a hosted Worker.

[Open recloset](https://recloset.sashamakam22.chatgpt.site/) · [Explore the design](https://github.com/sashamakam/the_closet_club/blob/main/DESIGN.md)

## Tools for workshops and campus

| Project | What it does |
| --- | --- |
| [Gesture Studio](https://github.com/sashamakam/gesture-studio) | Uses MediaPipe hand landmarks and a browser-based random forest to advance slides or control an escape room. |
| [Builders’ Yearbook](https://github.com/sashamakam/builders-yearbook) | Turns student projects into an interactive book with a searchable archive and a review queue. [Live yearbook](https://collective-builders-yearbook-2026.sashamakam22.chatgpt.site/) |
| [Endsem Comeback](https://github.com/sashamakam/endsem-comeback) | Combines study plans, past papers, focus sessions and MCP tools. [Study room](https://afterclass-studyroom-sasha.sashamakam22.chatgpt.site/) |
| [The Daily Byte](https://github.com/sashamakam/the-daily-byte) | Collects RSS and Atom stories, checks dates and duplicate links, and archives reviewed editions. |
| [ISTE Tic-Tac-Toe](https://github.com/sashamakam/tictactoe_iste) | A browser game for TechTatva with an automated opponent and local match statistics. |

## More experiments

| Project | What I explored |
| --- | --- |
| [Movie review sentiment](https://github.com/sashamakam/customer_review_prediction) | TF-IDF, three text classifiers and a React client for sentiment prediction. |
| [Football team tiers](https://github.com/sashamakam/fifa_analysis-tier_predictor-) | Comparing four models on completed seasons and exposing predictions through Gradio and FastAPI. |
| [Neural network from scratch](https://github.com/sashamakam/neuralnetworkfromscratch) | Forward passes, backpropagation and gradient descent in NumPy. |
| [Bengaluru house prices](https://github.com/sashamakam/bengaluru_house_price_predictor) | A random forest for historical property listings and a location-aware estimation form. |
| [RUGVED exercises](https://github.com/sashamakam/SashaMakam_RUGVED) | Python, OpenCV tracking, regression, decision trees and clustering. |
| [Calculator](https://github.com/sashamakam/simplecalculator) | Sending React form inputs to a FastAPI service and handling calculation errors. |
