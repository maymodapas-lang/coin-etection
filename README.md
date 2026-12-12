# Coin Detection & Counting (`coin-etection`)

A Python computer vision notebook built in Google Colab for detecting and counting circular/coin objects in images using classical image processing and morphological/geometric filtering.

## Tech Stack & Libraries
- **Python**
- **NumPy** (`np.float32` array handling and numerical operations)
- **OpenCV (`cv2`)** (image processing and contour/feature operations)
- **Matplotlib (`pyplot`)** (visualization of images and results)
- **SciPy (`ndimage`)** & **scikit-image (`measure`)** (region properties and geometric measurements)

## Key Parameters & Pipeline Overview
- **Image Dimensions & Filtering Thresholds:** Configured via parameters such as `H`, `W`, `MIN_AREA`, `MIN_CIRC` (circularity threshold), and `GAP` (spacing/gap factor), alongside `FORCE_SYNTHETIC` and `SIZES` (`[28, 38, 50]`) for synthetic test generation (`make_image`) when evaluating detection behavior under varying noise (`noise_mult`).
- **Workflow:** Load or generate input image -> preprocess/convert array types -> detect candidate regions -> filter valid coins by area, circularity, and spacing -> visualize and count detected coins.

## How to Run
1. Open `coin_detection_colab.ipynb` in **Google Colab** (or click **Open in Colab** when viewing the notebook on GitHub).
2. Run the cells sequentially (`Runtime` -> `Run all` or `Shift + Enter`).
3. Adjust parameters like `MIN_AREA`, `MIN_CIRC`, `GAP`, or `noise_mult` to test sensitivity on different images.
