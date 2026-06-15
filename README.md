# Medical Image Enhancement Using Deep Learning

<p align="center">
  <img src="./Medical Image Enhancement.jpeg" alt="Medical Image Enhancement Poster" width="100%">
</p>

---

## Overview

This project focuses on enhancing low-light grayscale medical images using Deep Learning based image enhancement techniques.

Medical images such as CT scans, MRI scans, and X-ray images often suffer from poor illumination, low contrast, and hidden anatomical details, making diagnosis difficult.

To solve this problem, we implement a simplified version of Zero-DCE (Zero Reference Deep Curve Estimation) adapted specifically for grayscale medical imaging and compare its performance against other state-of-the-art enhancement methods.

---

## Problem Statement

Low-light medical images create several challenges:

- Poor illumination  
- Low contrast  
- Hidden anatomical structures  
- Reduced diagnostic visibility  
- Noise amplification in traditional enhancement methods  

The objective is to enhance image quality while preserving important structural details for better clinical analysis.

---

## Proposed Approach

The project adapts the Zero-DCE architecture proposed by Guo et al. for grayscale medical image enhancement.

Main modifications:

- Converted RGB architecture to grayscale domain  
- Reduced curve parameter maps from 24 to 8  
- Removed color consistency loss  
- Lightweight CNN architecture for faster inference  
- Real-time capable enhancement pipeline  

---

## Model Architecture

The model consists of:

- 7 Convolution Layers  
- 32 Filters per Layer  
- Curve Estimation Network (DCE-Net)  
- Iterative Enhancement Module  
- Final Enhanced Output Generation  

### Pipeline

```text
Input Medical Image
       ↓
Feature Extraction CNN
       ↓
Predict 8 Curve Parameter Maps
       ↓
8 Iterative Enhancement Steps
       ↓
Enhanced Medical Image
```

---

## Enhancement Formula

The enhancement process follows iterative curve estimation.

```math
I(t+1) = I(t) + r(t)(I(t)^2 - I(t))
```

Where:

- I(t) → Input image at iteration t  
- r(t) → Predicted enhancement parameters  

The process is repeated for 8 iterations.

---

## Loss Function

The model uses non-reference loss based training.

```math
L = Lspa + 10Lexp + 200Ltv
```

Where:

- Lspa → Spatial consistency loss  
- Lexp → Exposure control loss  
- Ltv → Total variation loss  

---

## Dataset

Dataset contains grayscale medical images including:

- X-Ray Images  
- CT Scan Images  
- MRI Images  

Benchmark:

- 6 Low-light medical images used for evaluation  

---

## Methods Compared

This project compares performance with:

1. Guo et al. (Zero-DCE)  
2. Zhang et al. (KinD)  
3. Wei et al. (RetinexNet)  

---

## Evaluation Metrics

Performance evaluation uses:

- Entropy  
- SSIM (Structural Similarity Index)  
- PSNR (Peak Signal to Noise Ratio)  
- LPIPS (Learned Perceptual Image Patch Similarity)  

---

## Quantitative Results

| Metric | Guo et al. | Zhang et al. | Wei et al. |
|----------|------------|------------|------------|
| Entropy | 4.2479 | 5.5571 | 4.9938 |
| SSIM | 0.6831 | 0.6646 | 0.4703 |
| PSNR | 24.0523 | 21.4928 | 17.4808 |
| LPIPS | 0.2467 | 0.2979 | 0.3854 |

---

## Experimental Observations

### Guo et al.

- Best structural preservation  
- Higher PSNR performance  
- Lower LPIPS score  
- Better perceptual quality  
- Stable enhancement across images  

### Zhang et al.

- Better contrast enhancement  
- Sometimes creates unnatural sharp transitions  
- Higher entropy due to aggressive enhancement  

### Wei et al.

- Lower structural preservation  
- Lower PSNR values  
- Weak illumination estimation in very low-light conditions  

Overall, Guo et al. provided the best balance between enhancement quality and structural consistency.

---

## Repository Structure

```bash
Medical_Image_Enhancement/
│
├── KinD-master/
│
├── RetinexNet output/
│
├── RetinexNet-master/
│
├── Zero-DCE-master/
│
├── ZeroDCE output/
│
├── input/
│
├── kind output/
│
├── og/
│
├── Copy of technique-wise.pdf
├── Design.pdf
├── Medical Image Enhancement.jpg.jpeg
└── README.md
```

---

## Technologies Used

- Python  
- TensorFlow  
- Deep Learning  
- CNN (Convolutional Neural Networks)  
- Medical Image Processing  
- Computer Vision  

---

## Future Improvements

Potential future work:

- MRI specific enhancement optimization  
- CT scan specific enhancement models  
- Adaptive loss functions  
- GAN based enhancement architecture  
- Real-time hospital PACS integration  

---

## Conclusion

This project proposes a simplified grayscale version of Zero-DCE for medical image enhancement.

The model is:

- Lightweight  
- Fast  
- Computationally efficient  
- Suitable for real-time applications  

Experimental results demonstrate strong structural preservation and superior enhancement quality compared with competing methods.

---

## Research References

[1] Guo et al. — Zero Reference Deep Curve Estimation (CVPR 2020)  

[2] Zhang et al. — KinD Low Light Enhancement (ACM Multimedia 2019)  

[3] Wei et al. — RetinexNet (BMVC 2018)  

---

## Contributors

Developed by:

- Namrakumar Koyani   
- Pradeep Kumar Saran
- Saksham Sharma  

Under guidance of:

Dr. Abhisek Paul

Indian Institute of Information Technology Vadodara  
International Campus Diu  

---

## License

Academic Research Project  
For educational and research purposes only.
