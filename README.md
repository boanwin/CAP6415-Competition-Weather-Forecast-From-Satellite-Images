# Weather Forecast from Satellite Images (CAP6415 Kaggle Competition)

## Method

Satellite images show clouds, not rain itself. The model learns which cloud patterns (how cold, dense, widespread
and textured the cloud tops are) go with the rain amounts measured for each image. Darker (colder) cloud tops
are the strongest rain signal.

### 1. Image features (81 per image)

Each image is summarized by features:

- **Brightness statistics:** mean, standard deviation, minimum, and 13 percentiles (0.1% to 99%)
- **Dark / bright pixel fractions:** fraction of pixels darker or brighter than many thresholds
- **Darkest pixels:** average of the darkest 1% and 10% of pixels
- **Texture:** average brightness change between neighboring pixels
- **Histogram:** fraction of pixels in 16 brightness bins
- **Centre of the image:** mean, darkest 1%, and fraction of dark pixels in the middle half
- **Cloud location:** average brightness of each block in a 4×4 grid
- **Storm cells:** darkest block, spread, and fraction of dark blocks in a 16×16 grid

### 2. Validation: time-blocked cross-validation

The months are split into 2-month blocks. Each block is set aside for testing once while the model is trained on
all other months. Whole months are used instead of random images because weather on nearby days is similar. 

### 3. Final model

- **LightGBM** regressor: 400 trees, learning rate 0.02, 15 leaves, at least 50 images per leaf,
  80% of images and 70% of features per tree (settings that limit overfitting).
- Rare storms with huge rain values can dominate training, so models are trained with the rain amount
  **capped at 10** and **capped at 20**.
- **6 models** in total (2 caps × 3 random seeds) are trained on all training data, and their predictions are averaged.
- Negative predictions are set to 0. The result is saved to `submission.csv`.

## How to run

**On Kaggle:**
1. Create a notebook and import weather_rain_lgbm.ipynb.
2. Add as input: the competition data, the training images, and the test images from the course OneDrive link.
3. Click **Run All**. The notebook prints the cross-validation results and saves `submission.csv`.

**Locally:** `pip install -r requirements.txt`, put the data (CSV files, image folders or zip files) in the same
folder as the notebook or in `./data`, and run all cells.

Random seeds are fixed, so re-running gives the same predictions.

## Results

| | RMSE | Rank |
|---|---|---|
| Model | 0.78 | |
| Baseline: always predict the average | 0.98 | |
| Public leaderboard | 0.32 | |
| **Private leaderboard (final)** | **9.32** | **10 of 22** |
