# Cats vs. Dogs

A Jupyter notebook that trains a TensorFlow/Keras convolutional model to classify cats and dogs, then predicts the class of one image.

## Run locally

1. In a Python virtual environment, install JupyterLab and the libraries imported by the notebook: `python -m pip install jupyterlab tensorflow numpy pillow`. The original package versions were not recorded.
2. Supply labeled images in separate training and test directories, each with `cats/` and `dogs/` subfolders. The data is not included.
3. Run `python -m jupyter lab` and open [dogs vs cats.ipynb](dogs%20vs%20cats.ipynb).
4. Replace the three hard-coded Windows paths with your training directory, test directory, and a single image to classify. Run the cells in order.

If you change the class folders, check `training_set.class_indices` before relying on the final prediction label.
