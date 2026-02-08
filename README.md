# pdf2cosense-rs

A Rust implementation of [mrsekut/pdf2cosense](https://github.com/mrsekut/pdf2cosense).

> **Note:** This project was created for learning Rust and will not be updated in the future. Please refer to the original repository for active development.

## Overview

Convert PDFs to Cosense (Scrapbox) format:
- Extract images from PDF (one per page)
- Upload images to Gyazo with OCR
- Generate JSON for Scrapbox import

## Prerequisites

- [Gyazo](https://gyazo.com) account (paid subscription may be required)
- [devbox](https://www.jetify.com/devbox) installed
- Gyazo Access Token:
  1. Go to https://gyazo.com/oauth/applications
  2. Click "New Application"
     - Name: e.g., `pdf2scrapbox`
     - Callback URL: `http://example.com`
  3. On the created application page, click "Generate" at the bottom
  4. Copy "Your access token" (other IDs are not needed)

## Usage

1. Clone this repository
2. Enter devbox shell:
   ```bash
   devbox shell
   ```
3. Create `.env` file:
   ```
   GYAZO_TOKEN="your_token_here..."
   ```
4. Place PDF files in `workspace/` directory
   - Multiple PDFs are supported
   - Directories containing images are also supported
5. Run:
   ```bash
   cargo run
   ```
   This will:
   - Convert each PDF page to an image
   - Upload to Gyazo
   - Generate Scrapbox JSON
   - Retrieve OCR text
   - Output: `out/hoge-ocr.json`
   - Note: Includes delays every ~100 pages to avoid DoS