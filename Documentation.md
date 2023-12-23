## Idea

The Landmask Indexing project aims to identify and index landmask areas within satellite imagery. By utilizing machine learning models, the project classifies specific regions of interest in the images, providing valuable insights into land features.

## How will this work?

The project processes satellite imagery using a combination of image analysis and machine learning. The main script, landmask_indexing.py, reads geotagged TIFF files, extracts relevant metrics from defined regions, and utilizes a trained machine learning model to classify landmask areas. The identified indices are then visualized on a heatmap, showcasing the distribution of different classes.

## Technologies Used

- Python
- NumPy
- Tifffile
- Matplotlib
- Seaborn
- scikit-learn
- Pandas