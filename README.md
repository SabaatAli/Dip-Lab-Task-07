# Dip-Lab-Task-07
# 1. Core Functionalities
The notebook utilizes standard Python libraries—OpenCV (cv2), NumPy, and Matplotlib—to perform advanced image processing. The primary functionalities include:

Grayscale Conversion: Loading images in grayscale to focus on intensity values rather than color information.

Frequency Domain Transformation: Using mathematical operations to separate an image into its frequency components.

Advanced Filtering: Implementing specific filters (Ideal, Butterworth, and Gaussian) to manipulate the frequency spectrum.

Spatial Domain Processing: Comparing frequency-based results with spatial domain techniques like Gaussian Blurring.

# 2. Implementation & Technical Working
A. Frequency Analysis (High and Low Pass)
The task involves decomposing an image into its frequency parts:

Low-Frequency Component: Represents the "smooth" parts of the image (overall shapes and structures).

High-Frequency Component: Represents "sharp" transitions, such as edges and fine details.

Working: The high-frequency image is typically obtained by subtracting a smoothed (low-frequency) version of the image from the original.

B. Frequency Domain Filters
The notebook implements three critical High-Pass Filters (HPF) used to sharpen images or detect edges:

Ideal High-Pass Filter (IHPF): Cuts off all frequencies within a specified radius and passes all others. It can sometimes result in "ringing" artifacts.

Butterworth High-Pass Filter (BHPF): Provides a smoother transition between filtered and unfiltered frequencies, reducing the ringing effect common in Ideal filters.

Gaussian High-Pass Filter (GHPF): Uses a Gaussian curve to provide the smoothest transition in the frequency domain, resulting in high-quality edge detection without artificial artifacts.

C. Spatial vs. Frequency Filtering
The notebook performs a comparison by applying a Spatial Gaussian Blur (cv2.GaussianBlur). While spatial filtering modifies pixels based on their neighbors, frequency filtering modifies the image by transforming it into its sine/cosine components (Fourier Transform), applying a mask, and then transforming it back.

# 3. Logical Flow of the Task
Setup: Import numpy, cv2, and matplotlib.pyplot.

Image Loading: Read the target image (e.g., 'building.jpg') in grayscale mode.

Filter Mask Creation: Functions like create_hpf_ideal or create_hpf_gaussian are used to generate the filter matrices based on the image's dimensions.

Application: The apply_filter function executes the transformation and masks the frequencies.

Visualization: Results are displayed using subplots to compare the effects of different cutoff values and filter types.
