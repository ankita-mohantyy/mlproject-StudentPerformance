# End to End Machine Learning Project

This project builds a complete machine learning workflow for predicting student math scores using a Flask web application. It covers data ingestion, preprocessing, model training, and deployment in a simple web interface.

## Project Overview

The goal of this project is to predict a student's math score based on features such as:

- Gender
- Race/Ethnicity
- Parental level of education
- Lunch type
- Test preparation course
- Reading score
- Writing score

The project follows a typical machine learning pipeline and stores trained artifacts in the artifacts folder.

## Tech Stack

- Python
- Flask
- pandas
- numpy
- scikit-learn
- seaborn
- matplotlib
- catboost
- xgboost

## Project Structure

- app.py: Flask application entry point
- src/components: data ingestion, transformation, and model training modules
- src/pipeline: prediction and training pipeline logic
- templates: HTML pages for the web interface
- notebook: exploratory data analysis and model training notebooks
- artifacts: trained models and processed data files

## Installation

1. Clone the repository.
2. Create a virtual environment:
   - Windows:
     - python -m venv venv
     - .\venv\Scripts\activate
3. Install dependencies:
   - pip install -r requirements.txt

## Running the Project

### Train the model

Run the data ingestion/training script:

- python src/components/data_ingestion.py

This will:

- read the dataset
- split it into train and test sets
- preprocess the data
- train and save the best model

### Start the Flask app

Run:

- python app.py

Then open your browser and go to:

- http://127.0.0.1:5000/

## Usage

1. Open the home page.
2. Enter the student-related details in the form.
3. Submit the form to get a predicted math score.

## Notes

- The trained model and preprocessing object are stored under the artifacts directory.
- Jupyter notebooks for EDA and experimentation are available in the notebook folder.

## License

This project is intended for educational and demonstration purposes.