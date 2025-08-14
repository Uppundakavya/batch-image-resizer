# Task 7 — Image Resizer Tool
This project resizes and optionally converts images in batch using Python and Pillow.

## Quick start
1. Create virtual environment
```
python -m venv .venv
.\.venv\Scripts\Activate.ps1  # Windows
source .venv/bin/activate       # macOS/Linux
```
2. Install dependencies
```
pip install -r requirements.txt
```
3. Place images inside the `images/` folder.

4. Run
```
python image_resizer.py --input ./images --output ./out --size 800x600
```
