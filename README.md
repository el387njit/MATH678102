# MATH678102
FINAL PROJECT FILES 

Hello!
I've been having issues with VS Code, so I have been using Google Collab to run my project. To run it, I have provided an .ipynb file.

There should be no issues running this file, but you will need to update some of the code depending on how you want to run the project. If you choose to run it on Google Colab, you will need to download the MovieLens Small dataset and upload it to Google Drive, and change the following lines in the setUp section:

path = '/content/drive/MyDrive/ml-latest-small/ratings.csv'
ratings = pd.read_csv(path)

path = '/content/drive/MyDrive/ml-latest-small/movies.csv'
movies = pd.read_csv(path)

The path needs to locate the file in your Google Drive. You can update the section "/ml-latest-small/" to what file you decide to save the dataset. 

The dataset used can be downloaded here: https://grouplens.org/datasets/movielens/latest/


