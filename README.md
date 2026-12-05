# Airbnb price prediction with k-nearest neighbours (C)

[![CI](https://github.com/Abdellah427/Algorithme_KNN/actions/workflows/ci.yml/badge.svg)](https://github.com/Abdellah427/Algorithme_KNN/actions/workflows/ci.yml)

Estimates the nightly price of an Airbnb listing from its features (guests,
bedrooms, bathrooms, beds, minimum and maximum nights, number of reviews) with
a **k-nearest-neighbours** regression written in plain C. A bonus mode searches
the value of *k* that minimises the mean absolute error on a held-out test set.

School project, CY Tech, 2022, by Abdellah Hassani and Sarah Bahhar.

## Try it in 30 seconds

Needs `gcc` and `make` (Linux, macOS, or WSL / MSYS2 on Windows):

```bash
git clone https://github.com/Abdellah427/Algorithme_KNN.git
cd Algorithme_KNN
make
./Algorithme_KNN
```

Then answer the prompts, for example:

```text
price                 <- predict a price
2 1 1 1 2 30 15       <- accommodates bedrooms bathrooms beds min_nights max_nights reviews
5                     <- k
bonus                 <- search the best k
1 10                  <- in the interval [1, 10]
exit
```

Output of that session (copied from the CI log, the price varies slightly
from run to run because ties are broken at random):

```text
The predicted price is : 82.40 $
Calculation time estimate : 72 sec
The most efficient value of k is : 9
```

The same scripted session runs on every push in [GitHub Actions](https://github.com/Abdellah427/Algorithme_KNN/actions/workflows/ci.yml).

## How it works

1. `FunctionCreatTable.c` reads the CSV files into an array of listings.
2. `Distance` computes the Euclidean distance between the new listing and every
   listing of the dataset on three features (guests, bedrooms, beds); the table
   is shuffled first so that ties are broken at random, then `Sort_Quick` (a
   hand-written quicksort) orders it by distance.
3. `Predict_Price` averages the price of the *k* closest listings.
4. `Find_Better_k` predicts every listing of `airbnbTest.csv` from
   `airbnbEntrainement.csv` (normalised features) for each *k* in the interval
   and keeps the one with the lowest mean absolute error.

## Layout

| Path | Content |
| --- | --- |
| `source/main.c` | Interactive menu |
| `source/FunctionAccommodation.c` | Distances, quicksort, prediction, best-k search |
| `source/FunctionCreatTable.c` | CSV parsing |
| `data/airbnb_donnees_propre.csv` | Cleaned dataset (7,916 listings) |
| `data/airbnbEntrainement.csv`, `data/airbnbTest.csv` | Normalised train / test split |

Portfolio: [abdellah-hassani.fr](https://abdellah-hassani.fr/#catalogue)
