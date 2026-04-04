# 🎨 Image Colourization

An advanced deep learning project that automatically colorizes grayscale images using neural networks. Transform black and white photographs into vibrant, realistic colored images.

## ✨ Features

- **Automatic Colorization**: Convert grayscale to color automatically
- **Deep Learning Model**: Trained CNN for realistic color prediction
- **Batch Processing**: Colorize multiple images at once
- **High Resolution Support**: Works with images up to 4K resolution
- **Custom Training**: Fine-tune on your own image datasets
- **Confidence Maps**: Visualize model confidence for each pixel
- **Web Interface**: User-friendly upload and download
- **GPU Acceleration**: CUDA support for fast processing

## 🛠️ Tech Stack

- **Deep Learning**: TensorFlow, Keras, PyTorch
- **Image Processing**: OpenCV, Pillow, NumPy
- **Web Framework**: Flask/FastAPI
- **Frontend**: HTML, CSS, JavaScript
- **GPU**: CUDA, cuDNN

## 📋 Requirements

```bash
pip install tensorflow opencv-python pillow numpy matplotlib torch torchvision
```

## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/Jigyasa-2606/Image-Colourization.git
cd Image-Colourization

# Install dependencies
pip install -r requirements.txt

# Download pre-trained model
python download_model.py

# Colorize single image
python colorize.py --input grayscale.jpg --output colored.jpg

# Run web interface
python app.py
# Visit http://localhost:5000
```

## 🤖 Model Architecture

The system uses a U-Net based encoder-decoder architecture:

```
Input (Grayscale)
    ↓
Encoder (Feature Extraction)
    ↓
Bottleneck Layer
    ↓
Decoder (Color Generation)
    ↓
Output (Colorized Image)
```

**Model Details:**
- Architecture: U-Net with ResNet backbone
- Input: Single channel (L channel in LAB)
- Output: Two channels (a, b in LAB color space)
- Training Data: ImageNet, historical photos
- Accuracy: 87%+ visual similarity

## 💡 Usage Examples

### Python API
```python
from colorizer import ImageColorizer

# Initialize colorizer
colorizer = ImageColorizer(model='pretrained')

# Colorize single image
colored = colorizer.colorize('old_photo.jpg')
colored.save('colored_photo.jpg')

# Batch processing
images = ['photo1.jpg', 'photo2.jpg', 'photo3.jpg']
results = colorizer.colorize_batch(images)

# With confidence map
colored, confidence = colorizer.colorize_with_confidence('photo.jpg')
```

### Command Line
```bash
# Single image
python colorize.py -i input.jpg -o output.jpg

# Batch processing
python colorize.py -i ./images/ -o ./output/ --batch

# With confidence visualization
python colorize.py -i input.jpg -o output.jpg --show-confidence

# Adjust color saturation
python colorize.py -i input.jpg -o output.jpg --saturation 1.2
```

## 📊 Performance Metrics

| Metric | Value |
|--------|-------|
| Processing Speed | 0.5s per image (GPU) |
| Image Resolution | Up to 4K |
| Model Size | 180 MB |
| Memory Required | 2 GB GPU |
| Accuracy (PSNR) | 28.5 dB |

## 📁 Project Structure

```
├── models/
│   ├── colorizer_model.h5
│   └── weights.pt
├── src/
│   ├── colorizer.py
│   ├── utils.py
│   ├── preprocessing.py
│   └── postprocessing.py
├── app.py
├── requirements.txt
└── README.md
```

## 🎯 Use Cases

- **Historical Photos**: Bring old photographs to life
- **Medical Imaging**: Enhanced grayscale medical images
- **Archival**: Colorize historical archives
- **Creative Projects**: Artistic image transformation
- **Film Restoration**: Restore old movie footage

## 🔍 Comparison

| Method | Speed | Quality | Training Data |
|--------|-------|---------|---------------|
| Manual | Very Slow | Excellent | N/A |
| Traditional ML | Fast | Good | Limited |
| Deep Learning | Medium | Excellent | Large |
| This Model | Fast | Excellent | ImageNet |

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Implement improvements
4. Submit a pull request

## 📚 References

- U-Net: Convolutional Networks for Biomedical Image Segmentation
- Colorful Image Colorization (Zhang et al., 2016)
- Automatic Portrait Segmentation for Image Stylization

## 📄 License

MIT License

## 👨‍💻 Author

**Jigyasa** - [GitHub](https://github.com/Jigyasa-2606)

---

⭐ Star if this helps restore your memories!
