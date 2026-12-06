# End-To-End Recommender System

## Project Overview
The End-to-End Recommender System is a Machine Learning-based application designed to recommend books to users based on collaborative filtering. The project encompasses a complete MLOps pipeline, including data ingestion, validation, transformation, model training, and a web-based user interface for interaction.

---

## Project Structure
The project is structured as a Python package books_recommender which contains the core logic, separated into various component to ensure modularity and maintainability.

---


### Key Directories and Files
* book-recommender-system/:The main package containing source code.
    * components/: Handles the stages of the ML Pipeline
            
        * State_00_data_ingestion.py: Handles downloading and extracting data.
        * State_01_data_validation.py: Validates the integrity of the data.
        * State_02_data_transformation.py: Transforms data for the model.
        * State_03_model_trainer.py: Trains the recommendation model.

        * pipeline/: Orchestrates the training process via training_pipeline.py
        * config/, entity/, constant/: Configuration and data definitions.
        * logger/, exception/: Logging and error handling utilities.

    * app.py: A Streamlit web application that servers as the user interface for getting recommendations and trigging training.

    * main.py: Entry point to trigger that training pipeline programmatically.

    * setup.py: Script for installing the project as a package.

    * Dockerfile: Defines the container environment for deployment.

    * requirements.txt: List python dependencies.

---


## Architecture & Workflow
The system follows a typical Machine Learning Pipeline architecture:

**1. Data Ingestion:** Raw data is acquired and prepared for processing.

**2. Data Validation:** Data is checked against schema expectations to ensure quality.

**3. Data Transformation:** Dat is cleaned and transformed(eg. creating pivot tables) suitable for the model.

**4. Model Training:** A Nearest Neighbors model (based on app.py inspection) is trained on the processed data.

**5. Inference:** The app.py uses the trained artifacts (model, pivot tables) to generate recommendations.

---

## Tech Stack
* Language: Python 3.11+
* Web Framework: Streamlit
* Machine Learning: Scikit-Learn(NearestNeighbor)
* Data Processing: Pandas, Numpy
* Containerization: Docker
* MLOPs: Modular pipeline design, logging, Exception Handling


---

## Features

**Book Recommendations:** Users can select a book and receive recommendations for similar books.

**Visual Interface:** Displays book covers and titles for recommendations using Streamlit.

**Training Pipeline:** Capability to re-train the model via the UI or command line.

**Dockerized:** Ready for deployment on cloud platforms like AWS.


---

