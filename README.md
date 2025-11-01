# Bulk Image Translate (Portable ZIP) - Windows (Open Source)

This is a portable ZIP package build for a local OCR + open-source MT pipeline.

Default stack:
- OCR: PaddleOCR (local)
- MT: Helsinki-NLP/opus-mt-zh-en (Hugging Face transformers)
- Output: CSV and optional translated images

What you will get after build:
- portable.zip containing:
  - venv\ (Python virtual environment with installed deps)
  - bulk_translate.py
  - run.bat (to run the tool)
  - example_images\ (sample images you provide)
  - README.md

Prereqs on Windows machine used to build:
- Python 3.9+ (64-bit) installed and on PATH
- PowerShell or CMD with admin rights not required
- Internet access for pip to download packages and model weights on first run

Quick build steps (one-time, on builder machine):
1. Create workspace and put files from this repo into it.
2. Open PowerShell in the workspace.
3. Run: build_zip.bat
   - This will create a virtualenv, install dependencies, and produce portable.zip in the workspace.

How to use the produced portable.zip on target machine:
1. Unzip portable.zip anywhere.
2. Open the unzipped folder and run run.bat (double-click or via CMD). Example:
   run.bat --input_dir example_images --output_dir out --device cpu --write_images
3. Results will be in the specified output_dir.

Notes & recommendations:
- First run may download PaddleOCR and Hugging Face model weights (requires internet).
- If target machines are offline, build the ZIP on a machine with internet so that venv contains downloaded packages and model caches.
- To reduce ZIP size: remove large model caches in the venv\Lib\site-packages\... or use ONNX runtime approach (advanced).
- If you have GPU and want faster inference, install a CUDA-compatible torch wheel into the virtualenv before zipping (modify build_zip.bat manually).