# OCR + PII Extraction Pipeline for Handwritten Documents

A comprehensive Python pipeline for extracting text from handwritten medical documents and identifying Personally Identifiable Information (PII).

## 🎯 Overview

This pipeline processes handwritten documents (JPEG format) through multiple stages:
1. **Image Pre-processing** - Deskew, enhance, and denoise images
2. **OCR** - Extract handwritten text using EasyOCR
3. **Text Cleaning** - Remove artifacts and normalize output
4. **PII Detection** - Identify sensitive information using hybrid approach
5. **Image Redaction** - Generate redacted versions with PII masked

## ✨ Features

- ✅ **Handwritten Text Recognition** - Optimized for handwritten medical documents
- ✅ **Automatic Deskewing** - Corrects tilted/rotated images
- ✅ **Robust PII Detection** - Uses Presidio, spaCy, and custom regex patterns
- ✅ **Multiple PII Types** - Detects names, phones, emails, SSN, MRN, dates, addresses
- ✅ **Visual Redaction** - Creates redacted images with PII masked
- ✅ **Comprehensive Reports** - JSON and CSV outputs with detailed results
- ✅ **Interactive Notebook** - Jupyter notebook with visualizations

## 📋 Requirements

- **Python**: 3.8 or higher
- **RAM**: 8GB minimum (16GB recommended)
- **OS**: Windows, macOS, or Linux

## 🚀 Quick Start

### 1. Install Dependencies

```bash
# Create virtual environment (recommended)
python -m venv ocr_env
ocr_env\Scripts\activate  # Windows
# source ocr_env/bin/activate  # macOS/Linux

# Install all dependencies
pip install -r requirements.txt

# Download spaCy language model
python -m spacy download en_core_web_sm
```

For detailed installation instructions, see [DEPENDENCIES.md](DEPENDENCIES.md).

### 2. Prepare Your Documents

Place your handwritten document images (JPEG) in the `samples/` directory.

### 3. Run the Pipeline

```bash
# Launch Jupyter Notebook
jupyter notebook

# Open: notebooks/ocr_pii_pipeline.ipynb
# Run all cells (Cell -> Run All)
```

## 📁 Project Structure

```
securelytix/
├── samples/                    # Input handwritten documents
│   ├── sample1.jpg
│   ├── sample2.jpg
│   └── sample3.jpg
├── output/
│   ├── preprocessed/          # Enhanced images
│   ├── redacted/              # PII-redacted images
│   └── results/               # JSON results and CSV reports
├── notebooks/
│   └── ocr_pii_pipeline.ipynb # Main pipeline notebook
├── requirements.txt           # Python dependencies
├── DEPENDENCIES.md           # Detailed dependency docs
└── README.md                 # This file
```

## 🔍 Usage

### Running the Complete Pipeline

The Jupyter notebook (`ocr_pii_pipeline.ipynb`) contains the complete pipeline with these sections:

1. **Setup & Dependencies** - Import libraries and configure paths
2. **Image Pre-processing** - Enhance image quality
3. **OCR Module** - Extract text with EasyOCR
4. **Text Cleaning** - Normalize and clean extracted text
5. **PII Detection** - Identify sensitive information
6. **Image Redaction** - Create redacted versions
7. **Visualization** - Display and analyze results
8. **Export** - Generate reports and save outputs

### Processing Custom Documents

```python
# Example: Process a single document
from pathlib import Path

# Initialize components
ocr_engine = HandwrittenOCR(languages=['en'])
pii_detector = PIIDetector()

# Process image
original, preprocessed = ImagePreprocessor.preprocess('path/to/document.jpg')
ocr_results = ocr_engine.extract_text(preprocessed)
cleaned_text = TextCleaner.clean(ocr_results['full_text'])
pii_items = pii_detector.detect_all(cleaned_text)

# Create redacted image
redacted = ImageRedactor.create_redacted_image(
    original, ocr_results, pii_items, 
    save_path='output/redacted/redacted_document.jpg'
)
```

## 📊 Output Files

The pipeline generates several output files:

### Pre-processed Images
- Location: `output/preprocessed/`
- Enhanced versions with deskew, contrast adjustment, and noise reduction

### Redacted Images
- Location: `output/redacted/`
- Original images with PII regions masked (black boxes)

### JSON Results
- Location: `output/results/results_*.json`
- Contains extracted text and detected PII for each document

### CSV Report
- Location: `output/results/pii_detection_report.csv`
- Comprehensive table of all detected PII across documents

## 🎨 Example Results

The notebook displays:
- **Side-by-side comparisons** - Original, pre-processed, and redacted images
- **Extracted text** - Complete OCR output
- **PII summary tables** - All detected PII with confidence scores
- **Highlighted text** - Text with PII markers
- **Statistics** - Processing metrics and PII distribution

## 🔧 Configuration

### Adjustable Parameters

In the notebook, you can customize:

```python
# OCR confidence threshold (0-1)
ocr_results = ocr_engine.extract_text(image, confidence_threshold=0.2)

# Enable GPU acceleration (if CUDA available)
ocr_engine = HandwrittenOCR(languages=['en'], gpu=True)

# Redaction color (default: black)
redacted = ImageRedactor.redact_image(image, boxes, color=(0, 0, 0))
```

### Custom PII Patterns

Add custom regex patterns for domain-specific PII:

```python
# In PIIDetector.__init__()
self.custom_patterns = {
    'CUSTOM_ID': r'\b[A-Z]{2}\d{6}\b',  # Example: AB123456
    # Add more patterns...
}
```

## 🧪 Testing

The pipeline has been tested with:
- ✅ Handwritten medical notes
- ✅ Clinic prescription forms
- ✅ Tilted/rotated documents
- ✅ Various handwriting styles
- ✅ Different image qualities

## 🐛 Troubleshooting

### Low OCR Accuracy
- Ensure image quality is sufficient (min 300 DPI recommended)
- Try adjusting confidence threshold
- Consider using GPU acceleration for better performance

### Missing PII Detection
- Review custom regex patterns for your specific PII types
- Adjust Presidio analyzer entities list
- Lower confidence threshold (may increase false positives)

### Installation Issues
See detailed troubleshooting in [DEPENDENCIES.md](DEPENDENCIES.md)

## 📝 Performance Notes

- **Processing Speed**: ~10-30 seconds per document (CPU)
- **GPU Acceleration**: 2-5x faster with CUDA-enabled GPU
- **Memory Usage**: ~2-4GB per document
- **Accuracy**: Varies by handwriting quality and image resolution

## 🔒 Privacy & Compliance

**Important**: This pipeline detects PII but does not guarantee 100% accuracy. For production use:

- ✅ Manual review of detected PII is recommended
- ✅ Implement additional security measures
- ✅ Ensure compliance with HIPAA, GDPR, or relevant regulations
- ✅ Use secure storage for processed documents
- ✅ Implement audit logging

## 📚 Documentation

- **Installation Guide**: [DEPENDENCIES.md](DEPENDENCIES.md)
- **API Documentation**: See docstrings in notebook classes
- **Examples**: Included in the Jupyter notebook

## 🤝 Contributing

Suggestions and improvements welcome! Areas for enhancement:
- Additional PII patterns for specific domains
- Improved OCR accuracy for challenging handwriting
- Support for additional image formats
- Multi-page document processing

## 📄 License

This project uses open-source dependencies. See [DEPENDENCIES.md](DEPENDENCIES.md) for license details.

## 🙏 Acknowledgments

Built with:
- [EasyOCR](https://github.com/JaidedAI/EasyOCR) - OCR engine
- [Microsoft Presidio](https://microsoft.github.io/presidio/) - PII detection
- [spaCy](https://spacy.io/) - NLP and NER
- [OpenCV](https://opencv.org/) - Image processing

---

**Created**: December 2025  
**Version**: 1.0  
**Status**: Ready for use ✅
