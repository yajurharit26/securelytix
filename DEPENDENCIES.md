# Dependencies Documentation

This document provides detailed information about all dependencies used in the SecurelyTix OCR + PII Detection pipeline.

---

## Core OCR and Image Processing

### **easyocr**
- **Purpose**: Optical Character Recognition (OCR) engine
- **Use Case**: Extracts text from handwritten documents and images
- **Key Features**:
  - Supports 80+ languages
  - Works with both printed and handwritten text
  - GPU acceleration support
  - Handles tilted and rotated images
- **Documentation**: [https://github.com/JaidedAI/EasyOCR](https://github.com/JaidedAI/EasyOCR)

### **opencv-python**
- **Purpose**: Computer vision and image processing library
- **Use Case**: Pre-processing images before OCR (resizing, denoising, rotation correction)
- **Key Features**:
  - Image filtering and enhancement
  - Geometric transformations
  - Edge detection and contour finding
- **Documentation**: [https://opencv.org/](https://opencv.org/)

### **Pillow**
- **Purpose**: Python Imaging Library (PIL) fork
- **Use Case**: Image loading, manipulation, and saving
- **Key Features**:
  - Wide format support (JPEG, PNG, TIFF, etc.)
  - Basic image operations
  - Image format conversions
- **Documentation**: [https://pillow.readthedocs.io/](https://pillow.readthedocs.io/)

### **numpy**
- **Purpose**: Numerical computing library
- **Use Case**: Array operations, mathematical computations on image data
- **Key Features**:
  - Efficient array operations
  - Mathematical functions
  - Image data manipulation
- **Documentation**: [https://numpy.org/](https://numpy.org/)

---

## PII Detection

### **presidio-analyzer**
- **Purpose**: PII (Personally Identifiable Information) detection framework
- **Use Case**: Identifies sensitive information like names, phone numbers, addresses, etc.
- **Key Features**:
  - Pre-built recognizers for common PII entities
  - Custom entity recognizers
  - Multi-language support
  - Confidence scoring
- **Documentation**: [https://microsoft.github.io/presidio/](https://microsoft.github.io/presidio/)

### **presidio-anonymizer**
- **Purpose**: PII anonymization and redaction
- **Use Case**: Redacts or masks detected PII entities
- **Key Features**:
  - Multiple anonymization strategies (redact, mask, replace)
  - Preserves document structure
  - Reversible anonymization support
- **Documentation**: [https://microsoft.github.io/presidio/](https://microsoft.github.io/presidio/)

### **spacy**
- **Purpose**: Natural Language Processing (NLP) library
- **Use Case**: Required by Presidio for entity recognition and text analysis
- **Key Features**:
  - Named Entity Recognition (NER)
  - Part-of-speech tagging
  - Dependency parsing
- **Documentation**: [https://spacy.io/](https://spacy.io/)
- **Note**: Requires language model download (e.g., `python -m spacy download en_core_web_lg`)

---

## Text Processing

### **python-Levenshtein**
- **Purpose**: Fast string matching and fuzzy string comparison
- **Use Case**: Improves text matching accuracy for PII detection
- **Key Features**:
  - Levenshtein distance calculation
  - String similarity metrics
  - Fast C implementation
- **Documentation**: [https://github.com/maxbachmann/Levenshtein](https://github.com/maxbachmann/Levenshtein)

### **fuzzywuzzy**
- **Purpose**: Fuzzy string matching library
- **Use Case**: Enhanced text matching and similarity scoring
- **Key Features**:
  - Token-based matching
  - Partial string matching
  - Choice selection from multiple options
- **Documentation**: [https://github.com/seatgeek/fuzzywuzzy](https://github.com/seatgeek/fuzzywuzzy)

---

## Data Handling & Visualization

### **pandas**
- **Purpose**: Data manipulation and analysis
- **Use Case**: Organizing and exporting PII detection results
- **Key Features**:
  - DataFrame structures
  - CSV/Excel/JSON export
  - Data aggregation and filtering
- **Documentation**: [https://pandas.pydata.org/](https://pandas.pydata.org/)

### **matplotlib**
- **Purpose**: Data visualization library
- **Use Case**: Visualizing detection results, image overlays
- **Key Features**:
  - Plot generation
  - Image display
  - Result visualization
- **Documentation**: [https://matplotlib.org/](https://matplotlib.org/)

### **jupyter**
- **Purpose**: Interactive notebook environment
- **Use Case**: Development, testing, and demonstration of the pipeline
- **Key Features**:
  - Interactive code execution
  - Inline visualizations
  - Markdown documentation
- **Documentation**: [https://jupyter.org/](https://jupyter.org/)

### **ipywidgets**
- **Purpose**: Interactive widgets for Jupyter notebooks
- **Use Case**: Creating interactive UI elements in notebooks
- **Key Features**:
  - Sliders, dropdowns, buttons
  - Interactive visualizations
  - Event handling
- **Documentation**: [https://ipywidgets.readthedocs.io/](https://ipywidgets.readthedocs.io/)

---

## Utilities

### **tqdm**
- **Purpose**: Progress bar library
- **Use Case**: Displaying progress during batch processing
- **Key Features**:
  - Progress bars for loops
  - Time estimation
  - Minimal overhead
- **Documentation**: [https://tqdm.github.io/](https://tqdm.github.io/)

---

## Installation Instructions

### 1. **Prerequisites**
- Python 3.8 or higher
- pip package manager
- Virtual environment (recommended)

### 2. **Setup Virtual Environment**
```bash
# Create virtual environment
python -m venv ocr_env

# Activate virtual environment
# On Windows:
ocr_env\Scripts\activate
# On Linux/Mac:
source ocr_env/bin/activate
```

### 3. **Install Dependencies**
```bash
# Install all dependencies
pip install -r requirements.txt

# Download spaCy language model (required for Presidio)
python -m spacy download en_core_web_lg
```

### 4. **Verify Installation**
```python
import easyocr
import cv2
from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine
print("All dependencies installed successfully!")
```

---

## System Requirements

### **Minimum Requirements**
- **OS**: Windows 10, Linux (Ubuntu 18.04+), or macOS 10.14+
- **RAM**: 8 GB
- **Disk Space**: 5 GB free space
- **Python**: 3.8+

### **Recommended Requirements**
- **OS**: Windows 11, Linux (Ubuntu 20.04+), or macOS 12+
- **RAM**: 16 GB or more
- **GPU**: NVIDIA GPU with CUDA support (for faster OCR processing)
- **Disk Space**: 10 GB free space
- **Python**: 3.10+

---

## Troubleshooting

### **Common Issues**

#### EasyOCR Installation Fails
```bash
# Try installing with specific version
pip install easyocr==1.7.0
```

#### Presidio Model Not Found
```bash
# Download required spaCy model
python -m spacy download en_core_web_lg
```

#### OpenCV Import Error
```bash
# Reinstall opencv-python
pip uninstall opencv-python
pip install opencv-python
```

#### GPU Support for EasyOCR
```bash
# Install PyTorch with CUDA support first
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
```

---

## Version Compatibility

This project has been tested with the following versions:
- Python: 3.8, 3.9, 3.10, 3.11
- EasyOCR: 1.7.0+
- Presidio: 2.2.0+
- OpenCV: 4.8.0+
- spaCy: 3.6.0+

---

## License Information

All dependencies are open-source with the following licenses:
- **EasyOCR**: Apache 2.0
- **OpenCV**: Apache 2.0
- **Pillow**: HPND License
- **Presidio**: MIT License
- **spaCy**: MIT License
- **pandas**: BSD 3-Clause
- **matplotlib**: PSF License

Please refer to individual package documentation for detailed license information.

---

## Additional Resources

- [EasyOCR Tutorial](https://github.com/JaidedAI/EasyOCR#usage)
- [Presidio Documentation](https://microsoft.github.io/presidio/getting_started/)
- [OpenCV Tutorials](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html)
- [Jupyter Notebook Guide](https://jupyter-notebook.readthedocs.io/en/stable/)
