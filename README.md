# Nano Banana Image Analysis

Automated image analysis pipeline: download RAW images from AWS S3 → convert to JPEG → analyze with Google Gemini API → save results back to S3.

## Features

✨ **Batch Processing** — Process up to 10 RAW images at once (configurable)

✨ **RAW to JPEG Conversion** — Automatically extracts embedded JPEG previews from RAW files using Pillow

✨ **AI Analysis** — Uses Google Gemini 2.0 Flash to analyze images (subject, setting, mood)

✨ **Cloud Storage** — Downloads from S3 `raw_images/` folder, uploads results to `image_analysis/` folder

✨ **Error Resilience** — Continues processing if one file fails; retries API calls with exponential backoff

## Prerequisites

- Python 3.8+
- AWS account with S3 access (bucket + credentials)
- Google Gemini API key
- `.env` file with credentials (see setup below)

## Setup

1. **Clone the repo:**
   ```bash
   git clone https://github.com/Anvesh217/image-analysis.git
   cd image-analysis
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Create `.env` file:**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and add your credentials:
   ```
   GEMINI_API_KEY=your_key_here
   AWS_ACCESS_KEY_ID=your_key_here
   AWS_SECRET_ACCESS_KEY=your_key_here
   AWS_REGION=us-east-1
   ```

4. **Open the notebook:**
   ```bash
   jupyter notebook nano_banana_image_analysis.ipynb
   ```

## Usage

Run the cells in order:
1. **Cell 1** — Install dependencies
2. **Cells 2–8** — Load config, verify credentials, initialize S3
3. **Cell 9** — Process all files (main workflow)

The notebook will:
- List up to 10 files from `s3://nano-banana-image-generation-project/raw_images/`
- Convert each to JPEG
- Analyze with Gemini API
- Save results locally and upload to `image_analysis/`

## Configuration

Edit values in **Cell 6** to customize:
```python
S3_BUCKET = 'nano-banana-image-generation-project'
S3_PREFIX = 'raw_images/'  # Folder to process
MAX_TO_PROCESS = 10        # Max files to process
```

## File Structure

```
image-analysis/
├── nano_banana_image_analysis.ipynb   # Main notebook
├── .env.example                        # Template for credentials
├── .gitignore                          # Git ignore rules
├── README.md                           # This file
└── requirements.txt                    # Python dependencies
```

## Troubleshooting

**"GEMINI_API_KEY not set"**
→ Check `.env` file exists and `GEMINI_API_KEY` is set

**"AWS credentials not found"**
→ Verify `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in `.env`

**"S3 connection failed"**
→ Check bucket name, region, and IAM permissions

**API rate limit errors**
→ Increase the `time.sleep(1)` delay in the processing loop (Cell 9)

## License

MIT — Feel free to use and modify!

## Notes

- **Never commit `.env` file** — It's in `.gitignore` for security
- API keys are masked in credential verification output
- Each image analysis is saved locally and uploaded to S3
