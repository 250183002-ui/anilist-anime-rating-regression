# Can We Predict Anime Ratings?

When I choose an anime, I can usually see its format, genres and episode count before I watch it. I wanted to know how much those details tell me about its AniList rating. If one series has 24 episodes and another has 12, should I expect their scores to differ by much?

In my episode-only model, that difference came to **0.35 rating points**. Using 20 features together helped considerably more. On 2,462 held-out titles, the full model predicted ratings with a mean absolute error of **6.90 points** on AniList’s 0–100 scale.

[Read the five-page report](./Aitzhanova_Ayazhan_HW1.pdf) · [Explore the notebook](./Aitzhanova_Ayazhan_HW1.ipynb)

## Data

I collected 15,925 anime titles through the AniList GraphQL API on October 15, 2026. The collection covers releases from 2000 through 2026. Each row represents one title, and the target is `averageScore`, AniList’s weighted average user rating.

Of the collected titles, 3,616 had no usable score. I kept the remaining **12,309 rated titles** for the analysis. A title with a missing episode count or duration could still be used: I filled missing numeric predictors with medians calculated from the training set.

[Raw CSV used by the notebook](https://drive.google.com/file/d/16eWLSbHOOCI6VTa1hfYtSCWLilxhS6zZ/view?usp=sharing) · [Cleaned CSV](https://drive.google.com/file/d/1F7YzdLKvcf2gFgBA_D1SoyStNXv2UPAm/view?usp=sharing) · [AniList API documentation](https://docs.anilist.co/guide/graphql/)

## What I compared

I split the rated titles into **9,847 training titles** and **2,462 test titles**, using random seed `307`. All four models were evaluated on the same test titles.

| Model | Predictors | Test MAE | Test RMSE | Test R² |
| --- | --- | ---: | ---: | ---: |
| Mean baseline | Training-set mean for every title | 9.214 | 11.230 | ≈ 0.000 |
| Simple linear regression | Episode count | 9.183 | 11.190 | 0.007 |
| Quadratic regression | Episode count and its square | 9.161 | 11.170 | 0.011 |
| Multiple linear regression | All 20 features | **6.898** | **8.673** | **0.403** |

The full model uses episode count, duration, release year and month, genre and studio counts, four format indicators, original-source and completion flags, and eight genre indicators. A title can belong to several genres. Its AniList ID is kept only so I can look up individual prediction errors.

## What I learned

**Twice as many episodes barely changed the prediction.** The simple model predicted 61.61 points for a 12-episode series and 61.96 for a 24-episode series. Adding a squared term gave the model a chance to fit a curve, but its test RMSE improved by only 0.020 points.

**The comparison between TV series and movies depends on what I hold fixed.** TV series averaged 67.40 in the dataset, compared with 62.37 for movies, a gap of 5.03 points. When I compared the fitted ratings at the same duration, release year and other predictor values, the gap was 7.26 points. The raw comparison and the regression answer different questions.

**The average error hides some large misses.** The full model reduced RMSE by 22.8% relative to the baseline. Yet it predicted 65.46 for anime ID `109820`, which had a recorded score of 28. It also missed in the other direction: ID `97731` scored 80 against a prediction of 54.85. The notebook examines these cases alongside the residual and Q–Q plots.

## Run the notebook

1. Download the **raw CSV** linked above and save it as `anilist_anime_raw.csv` in the same directory as `Aitzhanova_Ayazhan_HW1.ipynb`.
2. Install the dependencies and open the notebook:

   ```bash
   python -m pip install jupyterlab requests pandas numpy matplotlib statsmodels scikit-learn
   python -m jupyterlab Aitzhanova_Ayazhan_HW1.ipynb
   ```

3. Restart the kernel and run all cells in order. With the raw CSV present, the notebook reads the saved snapshot. If the file is absent, it collects data from AniList, so the row counts and ratings may differ from the report.

## Limits

These results describe titles that already had an AniList rating at the time of collection. A random split can also place a series in training and its sequel in testing. To find out how well the model predicts ratings for genuinely new titles, I would train on earlier releases, test on later ones and keep related franchises together.

**Author:** Ayazhan Aitzhanova  
**Course:** SDS307 — Modern Regression Analysis, SDU University
