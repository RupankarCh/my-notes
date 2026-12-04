# M1
Importance of Digital Watermarking:
- Copyright Protection
- Authentication
- Tampering Detection
- Prevention of Digital Piracy
- Secure Distribution

digital watermarking system is **a framework that embeds hidden identification information into digital media** and **later detects or extracts it** for ownership verification and authentication
```
          Watermark Information
          (Logo / Owner ID)
                  |
                  |
                  ▼
           +-------------+
           |  Watermark  |
           |  Embedding  | <----- Secret Key
           |  Algorithm  |
           +-------------+
                  ▲
                  |
                  |
          Original Host Media
          (Image / Audio /
           Video / Document)
                  |
                  ▼
          +----------------+
          |  Watermarked   |
          |     Media      |
          +----------------+
                  |
                  ▼
          Transmission /
          Storage / Editing
                  |
                  ▼
          +----------------+
          |   Watermark    |
          |   Detection /  |
          |   Extraction   |
          +----------------+
                  |
                  ▼
          Ownership Verification /
             Authentication
```

Types watermarking based on visibility, robustness and detection methods:
- Visible Watermarking, Invisible Watermarking
- Robust Watermarking, Fragile Watermarking, Semi-Fragile Watermarking
- Blind Watermarking, Non-Blind Watermarking(Requires original host media), Semi-Blind Watermarking(uses additional information)

- Robustness: remain detectable even after modifications or attacks
- Imperceptibility: embedded watermark should not noticeably affect the quality of the original media.
- Embedding capacity: amount of information that can be stored inside digital media.
- Blind Extraction: Does not require the original host media during watermark detection.

Common Performance Metrics:
- MSE (Mean Squared Error): Measures the **difference between original and watermarked media**.
- PSNR (Peak Signal-to-Noise Ratio): Measures the **quality of watermarked media**. Higher PSNR generally indicates better visual quality.
- NC (Normalized Correlation): Measures the **similarity between the original watermark and extracted watermark**.
- BER (Bit Error Rate): Measures the **number of incorrectly recovered bits**.

Benchmarking Process:
1. Select standard test images, audio or video files.
2. Apply different watermarking algorithms.
3. Embed the same amount of watermark information.
4. Apply common attacks such as compression, cropping and noise.
5. Measure imperceptibility, robustness and detection accuracy.
6. Compare the results to identify the best-performing system.

Properties of Steganalysis Systems:
- Detection Accuracy(cover object or stego object)
- Statistical Analysis
- Low False Positive Rate
- Generalization (detect hidden information created using different steganographic techniques)
- Efficiency (detect suspicious files within reasonable processing time)

---
# M2
- Message Coding: Message coding is the **process of converting watermark information into a coded format**, usually binary form.
- Message Vector: A message vector is a **numerical representation of the encoded message**
- Error Correction Coding (ECC) is a technique used to **detect and correct errors in watermark information during transmission or processing**
  - Hamming code is an error correction technique used to **detect and correct single-bit errors**, Parity bits are placed at positions that are powers of 2
- Correlation-based watermark detection is a technique that **identifies a watermark by measuring the similarity between the extracted watermark and the reference watermark**

Geometric Transformations:
- Rotation
- Scaling
- Translation: Shifting an image horizontally or vertically
- Cropping
- Flipping: Mirroring an image horizontally or vertically

Spatial Domain:
Watermarks are embedded by modifying pixel values, less resistant to geometric attacks.

Discrete Cosine Transformation(DCT) allows convert image information from spatial domain into frequency coefficients.

Polar Coordinate Domain:
- Represents image information using distance (radius) and angle.
- It helps handle geometric transformations such as rotation and scaling.
- It is useful in geometric watermarking for improving synchronization.

Dirty-Paper Coding (DPC) is an encoding technique in which the **sender knows the interference in advance and uses this information during watermark embedding.**

| Distortion | Meaning | Example |
|---|---|---|
| Volumetric | Changes the intensity or signal values. | Noise addition, brightness adjustment |
| Temporal | Changes the time sequence of media. | Frame insertion or deletion |
| Geometric | Changes the position, size or orientation. | Rotation, scaling, cropping |

Robust watermarking:
- Synchronization
- Feature-Based Watermarking: Uses stable image features such as corners and edges.
- Transform-Domain Techniques: DFT and DWT to improve resistance to geometric changes
- Error Correction Coding

Spread spectrum coding is a **watermarking technique** inspired by digital communication systems. It **distributes watermark information over a wide range of coefficients instead of embedding it in a single location.**Helps the watermark survive noise and signal processing attacks.

Redundant watermark embedding is a technique in which the same watermark information is embedded multiple times in different locations.

---
# M3

Scalar watermarking: watermark information is embedded by modifying individual numerical values or coefficients of digital media.

Lattice codes are **coding techniques that use regularly spaced points in a multidimensional space to represent information**, used in Dirty-Paper Coding.

Perceptual shaping is a technique that **adjusts the strength and location of watermark embedding according to human visual or auditory perception**.e.g., Embeds stronger watermarks in textured or detailed regions.

Perceptually significant coefficients are **frequency components that can be modified for watermark embedding** while maintaining acceptable media quality.

--- 
# M4










