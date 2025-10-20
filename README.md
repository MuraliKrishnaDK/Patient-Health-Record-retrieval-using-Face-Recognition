# Patient Health Record Retrieval using Face Recognition

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://python.org)
[![Django](https://img.shields.io/badge/Django-3.2.3-green.svg)](https://djangoproject.com)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.0-orange.svg)](https://tensorflow.org)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.5.2-red.svg)](https://opencv.org)
[![License](https://img.shields.io/badge/License-BTech%20Project-yellow.svg)](LICENSE)

A Django-based web application that uses deep learning and face recognition technology to securely retrieve patient health records. The system uses Transfer Learning with TensorFlow's Inception v3 model to identify patients and provide instant access to their medical information.

> **🎓 B.Tech Final Year Project** | **🏥 Healthcare Technology** | **🤖 AI/ML Application**

## 🎯 Project Overview

This application addresses the critical need for quick and accurate patient identification in healthcare settings. By leveraging facial recognition technology, medical staff can instantly access patient records, medical history, and emergency contact information - especially valuable in emergency situations where patient identification might be challenging.

## ✨ Features

- **🔐 Face Recognition Authentication**: Secure patient identification using trained deep learning models
- **📊 Patient Record Management**: Complete CRUD operations for patient health records
- **🎯 Real-time Face Detection**: Live face capture using OpenCV for dataset creation
- **🧠 Transfer Learning**: Utilizes pre-trained Inception v3 model for accurate face recognition
- **💾 Dual Database Support**: Firebase integration with local JSON fallback
- **📱 Responsive Web Interface**: User-friendly interface for medical staff
- **🔄 Model Retraining**: Capability to retrain the model with new patient data
- **🎤 Voice Feedback**: Text-to-speech notifications for system operations

## 🏗️ System Architecture

### Technology Stack

- **Backend Framework**: Django 3.2.3
- **Deep Learning**: TensorFlow 2.0, Keras
- **Computer Vision**: OpenCV 4.5.2
- **Database**: SQLite (local), Firebase (cloud support)
- **Frontend**: HTML5, CSS3, JavaScript, jQuery
- **Additional Libraries**: NumPy, Pandas, Pillow, gTTS

### Model Architecture

The system uses **Transfer Learning** with Google's Inception v3 model:
- Pre-trained on ImageNet dataset
- Fine-tuned top layer for face classification
- Bottleneck features extracted for efficient training
- Supports multiple patient face classes

## 📋 Prerequisites

- Python 3.7 or higher
- Webcam for face capture
- At least 4GB RAM
- CUDA-compatible GPU (optional, for faster training)

## 🚀 Installation

1. **Clone the repository**
```bash
git clone https://github.com/MuraliKrishnaDK/Patient-Health-Record-retrieval-using-Face-Recognition.git
cd "Patient Health Record retrieval using Face Recognition"
```

2. **Create a virtual environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r req.txt
```

4. **Set up the database**
```bash
python manage.py migrate
```

5. **Download Inception v3 model** (Automatic on first training)
The system will automatically download the Inception v3 model on first training run.

## 💻 Usage

### Starting the Application

1. **Run the Django development server**
```bash
python manage.py runserver
```

2. **Access the application**
```
http://localhost:8000/
```

### Adding a New Patient

1. Navigate to "Add Patient" section
2. Fill in patient details:
   - Name
   - Age
   - Blood Group
   - Address
   - Emergency Contact
   - Medical History
   - Current Diagnosis & History
   - Substance Abuse History
   - Occupation
   - State
   - Follow-up Details

3. **Capture Face Dataset**:
   - Click on "Capture Face Data"
   - Position face in front of webcam
   - System captures 100 face samples automatically
   - Press ESC to stop early

4. **Train the Model**:
   - Click "Train Model"
   - Wait for training completion (5-60 minutes depending on dataset size)
   - Voice notification confirms completion

### Retrieving Patient Records

1. Click "Fetch Patient Details"
2. Position patient's face in front of webcam
3. System automatically:
   - Captures face
   - Runs recognition
   - Displays complete patient information
   - Shows confidence score

### Updating Patient Records

1. Fetch patient details first
2. Click "Update Details"
3. Modify required fields
4. Save changes

## 📁 Project Structure

```
Patient Health Record retrieval using Face Recognition/
├── manage.py                 # Django management script
├── main.py                   # Face recognition inference
├── Train.py                  # Model training with transfer learning
├── face_dataset.py           # Face capture and dataset creation
├── rimage.py                 # Image preprocessing utilities
├── data.py                   # Data handling utilities
├── req.txt                   # Python dependencies
├── db.sqlite3                # SQLite database
│
├── project/                  # Django project configuration
│   ├── settings.py          # Project settings
│   ├── urls.py              # URL routing
│   ├── wsgi.py              # WSGI configuration
│   └── router.py            # API router
│
├── user/                     # Main application
│   ├── models.py            # Database models
│   ├── views.py             # View controllers
│   ├── forms.py             # Django forms
│   ├── urls.py              # App URL patterns
│   ├── admin.py             # Admin interface
│   ├── local_patient_data.json  # Local database fallback
│   │
│   ├── api/                 # REST API
│   │   ├── serializers.py
│   │   └── viewsets.py
│   │
│   ├── templates/           # HTML templates
│   │   └── user/
│   │       ├── index.html
│   │       ├── login.html
│   │       ├── register.html
│   │       ├── rating.html
│   │       └── error.html
│   │
│   ├── static/              # Static files
│   │   └── user/
│   │       ├── css/
│   │       ├── js/
│   │       └── images/
│   │
│   └── migrations/          # Database migrations
│
└── logs/                    # Model files and logs
    ├── output_graph.pb      # Trained model
    ├── output_labels.txt    # Patient labels
    ├── imagenet/            # Inception v3 model
    └── retrain_logs/        # TensorBoard logs
```

## 🧪 Model Training Details

### Transfer Learning Process

1. **Base Model**: Inception v3 pre-trained on ImageNet
2. **Bottleneck Features**: 2048-dimensional feature vectors
3. **Custom Top Layer**: Fully connected layer for patient classification
4. **Training Parameters**:
   - Learning Rate: 0.01
   - Training Steps: 1000 (default)
   - Batch Size: 100
   - Validation Split: 10%
   - Test Split: 10%

### Dataset Requirements

- Minimum 20 images per patient
- 100 images recommended for optimal accuracy
- Images captured from multiple angles
- Various lighting conditions
- Different facial expressions

## 🔧 Configuration

### Training Parameters

Edit `Train.py` to customize training:

```python
--how_many_training_steps    # Default: 1000
--learning_rate               # Default: 0.01
--train_batch_size           # Default: 100
--validation_percentage      # Default: 10
--testing_percentage         # Default: 10
```

### Image Augmentation

```python
--flip_left_right            # Mirror images horizontally
--random_crop                # Random crop percentage
--random_scale               # Random scale percentage
--random_brightness          # Brightness variation
```

## 📊 Performance Metrics

The system tracks:
- Training accuracy
- Validation accuracy
- Cross-entropy loss
- Test accuracy (final evaluation)
- Recognition confidence scores

View training progress in TensorBoard:
```bash
tensorboard --logdir=logs/retrain_logs
```

## 🔒 Security Considerations

- Patient data stored securely
- Face recognition with confidence thresholds
- Unknown face detection (<60% confidence)
- Access control through Django authentication
- HIPAA compliance considerations for production

## 🐛 Troubleshooting

### Common Issues

**1. Camera not detected**
```bash
# Check camera permissions
# Try different camera index in face_dataset.py
cam = cv2.VideoCapture(1)  # Try 0, 1, 2
```

**2. TensorFlow warnings**
```python
# Already handled in code
os.environ['TF_CPP_MIN_LOG_LEVEL']='2'
```

**3. Low recognition accuracy**
- Capture more training images (100+ per patient)
- Increase training steps
- Ensure good lighting during capture
- Capture from multiple angles

**4. Training too slow**
- Use GPU acceleration
- Reduce training steps
- Use cached bottleneck features

## 🚧 Future Enhancements

- [ ] Multi-factor authentication (face + ID)
- [ ] Mobile application
- [ ] Cloud deployment
- [ ] Advanced anomaly detection
- [ ] Integration with hospital management systems
- [ ] Support for face masks
- [ ] Age verification
- [ ] Emotion recognition for patient assessment
- [ ] Multi-language support

## 📝 Dataset Structure

```
dataset/
├── patient_1/
│   ├── 1.jpg
│   ├── 2.jpg
│   └── ...
├── patient_2/
│   ├── 1.jpg
│   ├── 2.jpg
│   └── ...
└── ...
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is developed as a B.Tech final year project. Please contact the repository owner for licensing information.

## 👥 Authors

- **Murali Krishna DK** - [GitHub](https://github.com/MuraliKrishnaDK)

## 🙏 Acknowledgments

- Google's Inception v3 model
- TensorFlow and Keras teams
- OpenCV community
- Django framework developers
- Stack Overflow community

## 📧 Contact

For questions, issues, or collaborations:
- GitHub: [@MuraliKrishnaDK](https://github.com/MuraliKrishnaDK)
- Project Link: [https://github.com/MuraliKrishnaDK/Patient-Health-Record-retrieval-using-Face-Recognition](https://github.com/MuraliKrishnaDK/Patient-Health-Record-retrieval-using-Face-Recognition)

## ⚠️ Disclaimer

This application is a proof-of-concept for educational purposes. For production use in healthcare settings:
- Ensure HIPAA compliance
- Implement robust security measures
- Conduct thorough testing
- Obtain necessary certifications
- Consult with legal and medical professionals

## 📚 References

- [TensorFlow Transfer Learning Guide](https://www.tensorflow.org/tutorials/images/transfer_learning)
- [Inception v3 Paper](https://arxiv.org/abs/1512.00567)
- [Django Documentation](https://docs.djangoproject.com/)
- [OpenCV Face Recognition](https://docs.opencv.org/master/d7/d8b/tutorial_py_face_detection.html)

---

**⭐ If you find this project helpful, please consider giving it a star!**

