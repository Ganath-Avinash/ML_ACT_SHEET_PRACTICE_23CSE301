# Machine Learning lab

**One notebook per idea: train it, test it, look at the result.** Course 23CSE301, in Python with scikit-learn.

| Folder | Method | Data | Result on held-out data |
|---|---|---|---|
| `5_Linear Regression` | Linear regression | Salaries; Chicago taxi fares | Taxi: R² 0.98 |
| `6_Logistic_Regression` | Logistic regression | Diabetes | 79.9% accuracy |
| `7_Decision_Trees` | Decision tree | Diabetes; social network ads | 72.7%; 83.8% |
| `8_SVM` | Support vector machine | Diabetes; a tiny example | 79.7% on diabetes |
| `9_K_Nearest_Neighbour` | K-nearest neighbours | `data.csv`; a tiny example | 95.9% on `data.csv` |
| `10_K_Means` | K-means | Amazon customers; image compression | |
| `11_PCA` | Principal component analysis | Built-in data | |
| `12_Random_Forest` | Random forest | `data.csv`; fruits | 98.8%; 96.7% |

Accuracy alone can mislead when one class is rare, as in the diabetes data. Read it with the other scores in each notebook. The tiny examples have only a few test rows, so their scores mean nothing.

Folders 1 to 4 are reading material: the curriculum, an introduction, evaluation metrics and approaches.

## Run it

```bash
pip install numpy pandas scikit-learn matplotlib seaborn pillow jupyter
jupyter notebook
```

Some notebooks look for their data file next to them. If one can't find it, copy it from the `Data` or `Dataset` folder.

Coursework by [Ganath Avinash](https://github.com/Ganath-Avinash), B.Tech Computer Science, Amrita Vishwa Vidyapeetham, Chennai.
