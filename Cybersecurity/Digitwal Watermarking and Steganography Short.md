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
