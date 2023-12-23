## Algorithm
The algorithm is a recursive function that analyzes a 2D data array to identify specific regions of interest based on a set of conditions. Here's a step-by-step explanation of how the algorithm works:

### a. `read_image` function:
- Takes as input an original TIFF image (`original_tif`) and two tuples representing the top-left and bottom-right coordinates of a rectangular region (`top_left`, `bottom_right`).
- Returns a cropped version of the original image using NumPy array slicing. The shape of the output array is determined by the provided coordinates, and only the first three channels (`0:3`) are retained.
```
def read_image(original_tif, top_left, bottom_right):
    return original_tif[top_left[0]:bottom_right[0]+1, top_left[1]:bottom_right[1]+1, 0:3]
```

### b. `calculate_image_metrics` function:
- Takes as input an image array (`image_array`).
- Computes and returns four image metrics: mean value, standard deviation, 25th percentile, and 75th percentile.
```
def calculate_image_metrics(image_array):
    mean_value = np.mean(image_array)
    std_value = np.std(image_array)
    percentile_25 = np.percentile(image_array, 25)
    percentile_75 = np.percentile(image_array, 75)
    return np.array([mean_value, std_value, percentile_25, percentile_75])
```

### c. `get_indices` function:
- Takes several parameters including the original TIFF image (`original_tif`), a binary data matrix (`data`), a model for predictions (`model`), maximum and minimum square sizes (`max_square`, `min_square`), a filling factor (`filling`), and previous row and column start indices (`prev_row_start`, `prev_col_start`).
- Iterates over the data matrix in squares of size `max_square`, starting from the specified indices.
- Checks if the number of "1" values in the square exceeds a certain threshold (`max_square * max_square * filling`). If true, it assumes the square contains a region of interest.
- If a region of interest is identified:
  - Calls `read_image` to extract the corresponding image.
  - Calculates image metrics using `calculate_image_metrics`.
  - Constructs a DataFrame (`X`) with the calculated features.
  - Uses the provided `model` to predict Hs class based on the features.
  - Stores the indices and predicted Hs class in a global variable named `indices`.
- If the number of "1" values is below the threshold, the function recursively calls itself on smaller squares (`int(max_square / 2)`) until the minimum square size is reached.
```
def get_indices(original_tif, data, model, max_square, min_square, filling=0.999, prev_row_start=0, prev_col_start=0):
    height = len(data)
    width = len(data[0])
    if max_square < min_square:
        return

    for row_start in range(0, height - (height % max_square), max_square):
        for col_start in range(0, width - (width % max_square), max_square):
            sub_list = []
            for i in range(row_start, row_start + max_square):
                sub_list.append(data[i][col_start:col_start + max_square])

            amount = sum(line.count(1) for line in sub_list)

            if amount > (max_square * max_square * filling):
                top_left = (row_start + prev_row_start, col_start + prev_col_start)
                bottom_right = (row_start + prev_row_start + max_square - 1,
                                col_start + prev_col_start + max_square - 1)

                image = read_image(original_tif, top_left, bottom_right)
                features = calculate_image_metrics(image).tolist()
                X = pd.DataFrame([features], columns=["mean_value", "std_value", "percentile_25", "percentile_75"])
                indices[top_left, bottom_right] = model.model.predict(X)

            else:
                get_indices(original_tif, sub_list, model, int(max_square / 2), min_square, filling,
                            row_start + prev_row_start, col_start + prev_col_start)
```

## Execution:

The provided code includes file paths to specific files and folders. If you intend to use this code with different data or in a different directory structure, you would need to update these paths accordingly.
```
tif_file = r'your/new/path/your_tiff_file.tif'
shapefile = r'your/new/path/your_shapefile.shp'
datasets_folder = r'your/new/path/your_datasets_folder'
```

### a. Data Reading and Preprocessing
- The script begins by reading a geotiff file (`tif_file`) containing satellite imagery data.
- A landmask is extracted using the read_geotiff module, specifying a shapefile (`shapefile`) to define the geographical boundaries.
```
tif = tifffile.imread(tif_file)
landmask = read_geotiff.get_landmask_and_error(tif_file, shapefile)
```

### b. Model Training
- The script trains a machine learning model (`tif_model.TifModel`) using a specified dataset folder (`datasets_folder`).
- The model is trained to predict Hs (wave height) class for different regions in the geotiff data.
```
model_class = tif_model.TifModel()
model_class.model_build_rf()
# model_class.model_fit_multiple(datasets_folder)
model_class.model_fit(512, datasets_folder)
```

### c. Classification and Visualization
- The script applies the trained model to classify regions within the geotiff data based on specific criteria.
- The identified regions and their corresponding indices are stored in the indices dictionary.
- The script then visualizes the classified regions on a heatmap, with different colors representing different land cover classes.
```
indices = {}
get_indices(tif, landmask, model_class, 512, 32)

landmask = np.array(landmask)
aspect_ratio = landmask.shape[1] / landmask.shape[0]
fig = plt.figure(figsize=(6 * aspect_ratio, 6))
heatmap = sns.heatmap(landmask, cmap='gray', vmin=0, vmax=1, cbar=False)
heatmap.set_xticks([])
heatmap.set_yticks([])

for key, value in indices.items():
    square_size = key[1][0] - key[0][0] + 1
    x = int((key[0][1] + key[1][1]) / 2) + 1
    y = int((key[0][0] + key[1][0]) / 2) + 1
    fontsize = int(math.log2(square_size)) - 4
    plt.text(x, y, str(value[0]), color='black', ha='center', va='center', fontsize=fontsize, fontweight='normal')
    colors = {5: '#eb3434', 4: '#eb6834', 3: '#eb9934', 2: '#ebcd34', 1: '#d9eb34', 0: '#83eb34'}
    plt.gca().add_patch(plt.Rectangle((x - square_size // 2, y - square_size // 2),
                                      square_size, square_size, linewidth=0.1, edgecolor='white', facecolor=colors[int(value[0])]))

    plt.savefig('plot.png', dpi=2500, bbox_inches='tight', pad_inches=0)
    plt.show()
```