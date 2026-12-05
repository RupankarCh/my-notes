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

Advantages of Transform-Domain Watermarking:
1. Spatial Domain modifies pixel values directly while Transform-Domain Modifies frequency coefficients.
2. Provides better robustness against signal processing attacks.
3. Improves resistance to compression and filtering.
4. Allows embedding in selected frequency components.
5. Helps maintain a balance between imperceptibility and robustness.
6. Supports reliable watermark detection.
   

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

Geometric Watermarking Models:
- Template-Based Model: Uses a special template or reference pattern.
- Feature-Based Model: Uses stable image features such as corners, edges and key points.
- Transform-Invariant Model: Uses mathematical transformations such as DFT and other invariant representations.


---
# M3

Scalar watermarking: watermark information is embedded by modifying individual numerical values or coefficients of digital media.

Lattice codes are **coding techniques that use regularly spaced points in a multidimensional space to represent information**, used in Dirty-Paper Coding.

Perceptual shaping is a technique that **adjusts the strength and location of watermark embedding according to human visual or auditory perception**.e.g., Embeds stronger watermarks in textured or detailed regions.

Perceptually significant coefficients are **frequency components that can be modified for watermark embedding** while maintaining acceptable media quality.

--- 
# M4

Selective Authentication: verifies only important parts of digital content while allowing acceptable modifications in other areas.

Localization: It identifies the exact region where unauthorized modification or tampering has occurred

Restoration: It is the process of recovering or reconstructing the original content of a damaged region.

Common Attacks:
- Compression Attack
- Cropping Attack
- Forgery Attack: Inserts a fake watermark to claim false ownership.

LSB (Least Significant Bit) steganography is a technique that hides secret information by modifying the last bit of image pixel values.

LSB Substitution: Hides secret bits in the least significant bits of image pixels.

embedding optimization techniques:
- Cost Function: Selects pixels with minimum modification impact.
- Adaptive Embedding based on location
- Genetic Algorithms (GA)
- Particle Swarm Optimization (PSO)

Collusion attack occurs when **attackers compare multiple differently watermarked copies of the same digital content to estimate and remove the watermark**.

---
# M5

Advanced embedding optimization techniques:
1. Cost Function: Assigns a numerical cost to each possible embedding location. A lower cost means less expected distortion.
2. Syndrome Coding: Uses techniques such as Syndrome-Trellis Codes (STCs) to reduce the number of modifications needed for embedding.
3. Heuristic Search: Genetic Algorithms (GA) and Particle Swarm Optimization (PSO) can search for suitable embedding locations.
4. Feature Analysis: Analyses edges, textures and smooth regions before embedding.
5. Distortion Minimization: Selects embedding changes that preserve the original media quality.

Performance measurement:
- PSNR: Higher PSNR indicates better image quality.
- MSE: Lower MSE indicates less distortion.

types of steganalysis algorithms:
- Statistical Steganalysis
- Signature-Based Steganalysis: Searches for known patterns or signatures produced by particular embedding algorithms.
- Feature-Based Steganalysis
- Machine Learning-Based Steganalysis
- Deep Learning-Based Steganalysis: Uses CNNs and other deep learning models.

---
# Numericals

**LSB substitution**
Convert pixels to binary (64, 32, 16, 8, 4, 2, 1)/(For even decimal right binary will be 0, for odd 1)
Change the last bit of each pixel's binary number with corresponding message bit. 

**BitErrorRate(BER)**
BER=incorrect bits/total number of bits transmitted

**Watermark Detection Accuracy**
Accuracy = (TP + TN) ÷ (TP + TN + FP + FN) * 100

**Geometric/Coordinate transformation**
<img width="247" height="122" alt="image" src="https://github.com/user-attachments/assets/df42be2a-19ed-42ea-9693-30034d40c0c4" />
cos = 0, sin = 1
Where:
- (x, y) = Original coordinates.
- (x', y') = New coordinates.
- θ = Rotation angle.

**Hamming (7,4)**
Parity bits are placed at positions 1,2,4,8,16
S1 (positions 1,3,5,7): 0 ⊕ 1 ⊕ 1 ⊕ 1 = 1  (odd → error)
S2 (positions 2,3,6,7): 1 ⊕ 1 ⊕ 1 ⊕ 1 = 0  (even → OK)
S3 (positions 4,5,6,7): 0 ⊕ 1 ⊕ 1 ⊕ 1 = 1  (odd → error)
Syndrome S3 S2 S1 = 101₂ = 5  → error at position 5
Flip bit 5: 0110111 → 0110011


