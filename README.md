# opencv-aging-filter
Simple aging (vintage) image filter using Python, OpenCV and NumPy
# Aging Filter with OpenCV

A simple Python project that applies an "aging" effect to an image using OpenCV and NumPy.  
The filter reduces contrast, adds random noise, and blends a brown color overlay to simulate an old-photo look.

## Features

- Adjusts image contrast using `cv2.convertScaleAbs`
- Adds random noise to simulate grain
- Applies a semi-transparent color overlay using `cv2.addWeighted`
- Easy to tweak parameters (contrast, brightness, overlay color, and weight)

## How it works

The aging effect is built from three main steps:

1. **Contrast adjustment**  
   Uses a linear transform: `out = alpha * in + beta`, where:
   - `alpha` controls contrast (e.g., 0.8 for slightly lower contrast)
   - `beta` controls brightness (0 means no brightness shift)[web:23][web:25].

2. **Noise addition**  
   Creates a random noise image with `np.random.randint` and adds it to the original image using `cv2.add`.

3. **Color overlay**  
   Builds a solid color image with `np.full` and blends it with the original image using:  
   `out = (1 - weight) * image + weight * overlay` via `cv2.addWeighted`[web:11][web:59].

Typical ranges:
- `alpha`: about 0.5–1.5 (lower than 1 for softer, "older" look)[web:22][web:23].
- `beta`: about -50 to +50, if brightness adjustment is needed[web:22][web:28].
- `weight`: about 0.1–0.3 for a subtle color filter, higher for a stronger effect[web:55][web:59].

## Requirements

- Python 3.x
- OpenCV (`opencv-python`)
- NumPy

Install dependencies:

