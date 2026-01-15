🫁 COVID-19 Detection from Cough Audio using Deep Learning

This project explores the use of deep learning models to detect COVID-19 from cough audio signals.
Audio recordings are transformed into Log-Mel spectrograms, and multiple neural network architectures are trained and compared.

The goal is to evaluate how different model designs (CNN, CNN+LSTM, Deep CNN) perform on a binary classification task (COVID vs Healthy) using cough sounds.

📌 Project Motivation

COVID-19 primarily affects the respiratory system.
Cough sounds contain valuable acoustic patterns that can be analyzed using signal processing and deep learning techniques.

This project demonstrates how AI-based audio analysis can support non-invasive, low-cost, and scalable screening methods.

📂 Dataset
Dataset: Coswara COVID-19 cough dataset
Input: Cough audio recordings (.wav)
Labels:
0 → Healthy
1 → COVID (positive_mild, positive_moderate, positive_asymp)
Final dataset size:
Total samples: ~1875
Class imbalance present (more healthy samples)

🔧 Preprocessing Pipeline
Audio resampled to 16 kHz
Fixed duration of 5 seconds (padding or truncation)
Amplitude normalization
Conversion to Log-Mel spectrograms
64 Mel bands
Spectrograms used as model inputs


🧠 Models Implemented
1️⃣ CNN Baseline
Pure convolutional architecture
Treats spectrogram as an image
Learns spatial time–frequency patterns

2️⃣ CNN + LSTM
CNN extracts local features
LSTM captures temporal dependencies
Suitable for sequential audio modeling
3️⃣ Deep CNN
Deeper convolutional network
Increased representational capacity
Better precision and overall performance

🏋️ Training Details
Loss Function: BCEWithLogitsLoss
Optimizer: Adam
Batch Size: 32
Epochs: 10
Train / Validation / Test Split: 70% / 15% / 15%
Best model selected based on validation loss


📊 Evaluation Metrics
Models are evaluated using:
Accuracy
Precision
Recall
F1-score
Confusion Matrix
Training vs Validation Loss curves
| Model        | Accuracy | Precision | Recall | F1-score |
| ------------ | -------- | --------- | ------ | -------- |
| CNN Baseline | ~0.78    | ~0.79     | ~0.20  | ~0.33    |
| CNN + LSTM   | ~0.75    | ~0.60     | ~0.08  | ~0.14    |
| Deep CNN     | ~0.79    | ~0.89     | ~0.23  | ~0.37    |


🧪 Key Observations
CNN models learn strong spectral patterns from cough sounds
Temporal modeling (LSTM) did not significantly improve performance
Class imbalance affects recall for COVID cases
Precision is high, but recall remains challenging


🛠️ Technologies Used
Python
PyTorch
Librosa
NumPy, Pandas
Scikit-learn
Matplotlib
Google Colab


🚀 Future Work
Apply audio data augmentation to address class imbalance
Use pretrained audio models (e.g., AudioSet, wav2vec)
Explore attention-based or transformer architectures
Extend to multi-class respiratory disease detection
Validate on larger and more diverse datasets

👤 Author
Bhavanesh Nidamanuri
MSc AI / Machine Learning
EPITA
