# Dataset: Women's E-Commerce Clothing Reviews

## Source
- **Kaggle**: `nicapotato/womens-ecommerce-clothing-reviews`
  - URL: https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
  - File: `Womens Clothing E-Commerce Reviews.csv`

## Description
Customer reviews from an anonymous women's clothing e-commerce platform containing free-text reviews, star ratings (1–5), customer age, positive feedback counts, and product hierarchy categories (Division, Department, Class).
- **Instances**: 23,486 reviews × 10 columns (22,641 after dropping rows with empty `Review Text`)
- **Target**: `Rating` (1 to 5 stars)
- **Leakage Rule**: `Recommended IND` must NOT be used as an input feature.

## How to Obtain
1. Download the dataset from the Kaggle URL above (or run `kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip`).
2. Place `Womens Clothing E-Commerce Reviews.csv` inside `B3_Women's_Clothing_Reviews/`.
