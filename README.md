# Book Recommender System using Machine Learning

## Introduction

This project builds a book recommendation system using Machine Learning to help users find and discover books based on their personal preferences. The application uses real data and applies collaborative filtering and clustering to provide suitable recommendations.

## Features

- User-friendly web interface with Streamlit
- Book recommendations based on user selection
- Display book cover images and recommended book names
- Handle large datasets from BX-Books, BX-Book-Ratings, BX-Users

## Demo
![Book Recommender System](demo/demo.jpg)

## Directory Structure

```
book-recommender-system/
│
├── app.py                  # Main Streamlit application
├── Books_Recommender.ipynb # Notebook for analysis & model building
├── requirements.txt        # List of required libraries
├── setup.py                # Package configuration
├── README.md               # This documentation
│
├── artifacts/              # Contains pickle files: model, book_names, final_rating, book_pivot
├── data/                   # Contains raw data: BX-Books.csv, BX-Book-Ratings.csv, BX-Users.csv
├── env/                    # Python virtual environment (venv or conda)
└── src/                    # (Reserved for module packaging)
```

## Installation Guide

### Step 1: Clone the Project
```bash
git clone https://github.com/DuyNguyen-github/Books-Recommender-System-Using-Machine-Learning.git
cd book-recommender-system
```

### Step 2: Create and Activate Virtual Environment

**On Windows:**
```bash
python -m venv env
env\Scripts\activate
```

**On Linux/Mac:**
```bash
python3 -m venv env
source env/bin/activate
```

### Step 3: Install Required Libraries
```bash
pip install --upgrade pip
pip install -r requirements.txt
pip install ipykernel scipy==1.7.3
```

### Step 4: Prepare Data and Model

1. Ensure raw data files are in the `data/` directory:
   - BX-Books.csv
   - BX-Book-Ratings.csv
   - BX-Users.csv

2. Run the notebook `Books_Recommender.ipynb` to:
   - Load and process data
   - Build K-Nearest Neighbors (KNN) model
   - Save pickle files to the `artifacts/` directory:
     - `model.pkl` - Trained KNN model
     - `book_names.pkl` - List of book names
     - `final_rating.pkl` - Final book rating data
     - `book_pivot.pkl` - Book pivot matrix

### Step 5: Run the Application
```bash
streamlit run app.py
```

The application will start at `http://localhost:8501`

## Usage

1. Access the Streamlit web interface
2. Select or type a book name in the dropdown
3. Click the "Show Recommendation" button
4. View recommended books with their cover images

## System Requirements

- **Python**: >= 3.7, recommended 3.7 - 3.10
- **Main Libraries**:
  - streamlit
  - numpy
  - scikit-learn
  - pandas
  - scipy==1.7.3 (for Python 3.7)

## Technical Description

### Algorithms Used
- **K-Nearest Neighbors (KNN)**: Uses cosine distance to find the most similar books
- **Collaborative Filtering**: Based on user rating patterns

### Data Processing Pipeline
1. Load data from CSV files
2. Clean and process data (remove duplicates, handle missing values)
3. Build pivot matrix from rating data
4. Train KNN model on processed data
5. Save model and necessary data to pickle files

## Troubleshooting

### Error: ModuleNotFoundError: No module named 'scipy.sparse._csr'
Install the correct version of scipy:
```bash
pip install scipy==1.7.3
```

### Error: FileNotFoundError: No such file or directory: 'artifacts/model.pkl'
Ensure you have run the notebook to train and save the model

### Error: Kernel died in Jupyter
Install ipykernel:
```bash
python -m pip install ipykernel
```

## Data Used

The project uses the Book-Crossing dataset:
- **BX-Books.csv**: Detailed information about 271,379 books
- **BX-Book-Ratings.csv**: 1,149,780 book ratings from 77,805 users
- **BX-Users.csv**: Information about 278,858 users

## app.py File Structure

- `fetch_poster()`: Retrieves book cover image URLs from suggestion list
- `recommend_book()`: Main function to find the most similar books using KNN
- Streamlit interface with book selection dropdown and recommendation display button

## Contributing

All contributions, bug reports, and improvement ideas are welcome:
- Open GitHub Issues to report bugs
- Submit Pull Requests for improvements

## License

MIT License - See LICENSE file for details

## Author

- **DuyNguyen-github**
- Email: duynguyenak7@gmail.com
- GitHub: https://github.com/DuyNguyen-github

## References

- [Streamlit Documentation](https://docs.streamlit.io/)
- [Scikit-learn KNN](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.NearestNeighbors.html)
- [Book-Crossing Dataset](http://www2.informatik.uni-freiburg.de/~cziegler/BX/)

---

**Last Updated**: January 18, 2026
