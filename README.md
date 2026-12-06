# Assignment 4: K-means Clustering

Illia Vorobiov, SDT 408 Machine Learning for Data Science

K-means implemented from scratch with NumPy, used for clustering and for image compression. All notebooks are saved with their outputs, and each one ends with a summary of the results.

| # | Notebook | Task |
|---|---|---|
| 1 | [`Assignment4_1_Vorobiov.ipynb`](Assignment4_1_Vorobiov.ipynb) | K-means implementation, 4, 5 and 10 centroids, different initial approximations |
| 2 | [`Assignment4_2_Vorobiov.ipynb`](Assignment4_2_Vorobiov.ipynb) | Image compression to 16, 64 and 256 colors, palettes applied to another image |
| 3 | [`Assignment4_3_Vorobiov.ipynb`](Assignment4_3_Vorobiov.ipynb) | Clustering of cars by horsepower and weight, choice of the number of centroids |

## Key results

- **Part 1.** Five centroids fit `km_example_01.csv` best. K-means++ finds the best solution in 82 % of runs for K = 5, and random starts in about half.
- **Part 2.** PSNR is 27.5 / 32.4 / 36.5 dB for 16 / 64 / 256 colors. With a palette taken from another image, PSNR falls by 10 to 13 dB.
- **Part 3.** Two centroids suit the car data: light economical cars and heavy powerful cars. Four centroids give a reasonable finer split.

## Run

```bash
pip install -r requirements.txt
jupyter notebook
```

In Google Colab: *File → Open notebook → GitHub*. The data are loaded from this repository automatically.

## Data

- `data/km_example_01.csv`: provided with the assignment.
- `data/carsmall1.csv`: from Assignment 1.
- `images/china.jpg` ([danielbuechele](https://www.flickr.com/photos/danielbuechele/6061409035/)) and `images/flower.jpg` ([vultilion](https://www.flickr.com/photos/vultilion/6056698931/)): sample images from scikit-learn, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/).
