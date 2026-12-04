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
