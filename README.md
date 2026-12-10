# DIVP_Canny
# Canny Edge Detection from Scratch

## Project Overview
This project implements the **Canny Edge Detection algorithm from scratch using Python** in Google Colab. The objective is to understand the working of the Canny edge detector by implementing its five major stages and comparing the results with OpenCV's built-in Canny edge detection function.

The experiment uses a bookshelf image (`bookshelf2.jpg`) to demonstrate edge detection and study the effects of different Gaussian sigma values and threshold ratios.

## Algorithm Implementation

The Canny Edge Detection algorithm is implemented through the following five stages:

1. **Gaussian Smoothing:** Reduces image noise using a Gaussian filter.
2. **Gradient Calculation:** Uses Sobel X and Y operators to calculate gradient magnitude and direction.
3. **Non-Maximum Suppression:** Removes unnecessary pixels to produce thin and sharp edges.
4. **Double Thresholding:** Classifies pixels into strong, weak, and non-edge pixels based on threshold values.
5. **Edge Tracking by Hysteresis:** Retains weak edges connected to strong edges and removes isolated weak edges.

## Experimental Results

The algorithm was tested using a bookshelf image with the following parameters:

- Gaussian Sigma (σ): 1.5
- Low/High Threshold Ratio: 0.4
- Low Threshold: 111.95
- High Threshold: 279.88

### Comparison with OpenCV

The custom implementation was compared with OpenCV's Canny edge detector.

| Measurement | Result |
|---|---:|
| Pixel Agreement | 97.71% |
| Custom Edge Pixels | 32,394 |
| OpenCV Edge Pixels | 51,119 |

The comparison achieved **97.71% pixel agreement**, indicating that both implementations identify similar edge locations, although some differences remain.

## Parameter Analysis

The experiment also investigates the effects of different parameter values.

- **Gaussian Sigma:** Tested with values 1.0, 1.5, and 2.0 to observe the effects of smoothing on edge preservation.
- **Threshold Ratio:** Tested with values 0.2, 0.4, and 0.6 to study how threshold selection affects weak-edge detection and edge connectivity.

A smaller sigma preserves more image details, while a larger sigma produces stronger smoothing. Similarly, a lower threshold ratio allows more weak-edge candidates to be considered during hysteresis.

## Technologies Used

- Python
- NumPy
- OpenCV
- Matplotlib
- Google Colab

## Google Colab Notebook

The complete implementation, execution steps, intermediate outputs, OpenCV comparison, and parameter analysis are available in the following Google Colab notebook:

**[Open Canny Edge Detection – Google Colab](https://colab.research.google.com/drive/1-7tssDiUMj5tlml3G_oC9IYUrZmakpM3)**

## Conclusion

The project successfully demonstrates the implementation of the five stages of the Canny Edge Detection algorithm from scratch. The comparison with OpenCV achieved 97.71% pixel agreement. The experiments also demonstrate how Gaussian smoothing and threshold selection influence edge detection results.

This project provides a practical understanding of image processing techniques and the internal working of the Canny edge detection algorithm.
