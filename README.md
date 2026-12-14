# Sign Language Tutor

A real-time webcam-based sign recognition and learning prototype built with Python, computer vision and machine learning. It converts supported hand gestures into text and reads the resulting sentence aloud.

## Features

- Live hand landmark detection using MediaPipe and OpenCV.
- Single-hand recognition of letters (A–Z) and digits (0–9).
- Two-hand editing gestures: space, comma, full stop and backspace.
- Prediction stabilization and disambiguation of visually similar gestures.
- On-screen sign references, word suggestions and sentence editing.
- Background text-to-speech on Windows.

## Technology Stack

Python, OpenCV, MediaPipe, NumPy, Pandas, scikit-learn, Random Forest, pyttsx3 and Windows COM (pywin32).

## Project Structure

| File | Purpose |
|---|---|
| test.py | Live recognition and user interface |
| collect_data.py | Single-hand training data collection |
| collect_symbols.py | Two-hand symbol data collection |
| train_model.py | Single-hand classifier training |
| train_symbols.py | Symbol classifier training |
| dataset.csv | Single-hand training dataset |
| dataset_symbols.csv | Two-hand training dataset |
| model.pkl | Saved single-hand classifier |
| model_symbols.pkl | Saved symbol classifier |
| sign_images/ | 40 visual sign references |
| requirements.txt | Python dependencies |

## Recognition Pipeline

```mermaid
flowchart TD
    A[Webcam frame] --> B[MediaPipe hand landmarks]
    B --> C[Wrist-relative normalized coordinates]
    C --> D{Number of hands}
    D -->|One| E[42-feature classifier]
    D -->|Two| F[84-feature classifier]
    E --> G[Prediction stabilization]
    F --> G
    G --> H[Sentence and editing controls]
    H --> I[Word suggestions and speech]
```

MediaPipe extracts 21 landmarks per hand. Normalized x/y coordinates produce 42 features for one hand and 84 for two hands. Separate Random Forest classifiers predict the supported gesture classes.

## Installation and Execution

The current application targets Windows because the speech implementation imports pythoncom. Python 3.11 is a reasonable starting point; exact compatibility with the saved models and MediaPipe API has not been independently verified.

```bash
git clone https://github.com/r-roshan1001/sign-language-tutor.git
cd sign-language-tutor
```

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python test.py
```

Keep the saved models and sign_images directory alongside test.py and allow webcam access. Only load pickle models from trusted sources.

## Keyboard Controls

| Key | Action |
|---|---|
| Spacebar | Speak current sentence |
| R | Clear sentence |
| D | Delete last word |
| 1–3 | Select word suggestion |
| 1–2 | Resolve ambiguity when prompted |
| Q | Quit |

The SPACE gesture inserts a space; the keyboard spacebar triggers speech.

## Data Collection and Model Training

Back up existing datasets and models before collecting new samples or retraining.

```bash
python collect_data.py
python collect_symbols.py
python train_model.py
python train_symbols.py
```

Both training scripts use an 80/20 train/test split and report classification accuracy. The symbol classifier configures 200 trees with a fixed random seed; the single-hand classifier uses Random Forest defaults. No independently reproduced accuracy figure is claimed.

## Limitations and Future Enhancements

The prototype recognizes a fixed set of gestures, not unrestricted natural sign language. Lighting, hand orientation and training population can affect recognition. Future work includes signer-independent evaluation, dynamic gesture recognition, dependency version pinning and cross-platform speech support.

## Team and Personal Contributions

This is a collaborative final-year academic project.

**Rahul Roshan — Project Team Member**  
B.Tech, Information Technology  
Narula Institute of Technology, Kolkata, India  
GitHub: [r-roshan1001](https://github.com/r-roshan1001)

### My Contributions

- **Python application development:** Developed and integrated components of the webcam-based recognition application.
- **Data collection and preprocessing:** Collected labeled gestures and prepared normalized landmark features.
- **Machine learning:** Contributed to Random Forest model training and evaluation.
- **Computer vision:** Integrated OpenCV and MediaPipe for webcam capture and landmark detection.
- **Real-time gesture recognition:** Worked on classification, stabilization and sentence formation.
- **User interface development:** Contributed to the interactive interface, reference images and editing controls.
- **Text-to-speech integration:** Helped integrate spoken output for recognized text.
- **Testing and debugging:** Tested recognition behavior, investigated errors and improved functionality.
- **Research and documentation:** Contributed to technical research, methodology and project reporting.

### Original Repository and Attribution

The original repository is maintained by [Ritik Raj](https://github.com/ritikraj1061-cyber). Original source: [sign-language-tutor](https://github.com/ritikraj1061-cyber/sign-language-tutor).

This fork highlights my individual contributions to the shared project and retains original attribution. It does not claim sole authorship. Redistribution of the code, datasets, models and reference images is subject to applicable permissions.
