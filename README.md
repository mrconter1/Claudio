# Claudio Studio

In the world of sound engineering, music production, and language learning, the need to segment and label audio files is becoming increasingly important. Claudio Studio is an interactive application that allows users to visualize, annotate, and model their sound files, making the task of working with audio easy and intuitive.

**Project Purpose**

Claudio Studio was designed with the aim of simplifying the process of working with audio files by providing a user-friendly interface where waveforms can be visualized, annotated, and segmented. The application also provides functionality for training a simple machine learning model using the annotated data which can, for example, be used for tasks such as instrument recognition, music genre classification, or speech recognition.

<br />

**Table of Contents**
- [Project Overview](#project-overview)
- [Setup and Installation](#setup-and-installation)
- [Features](#features)
- [Usage](#usage)
- [Future Enhancements](#future-enhancements)

## Project Overview 

<p align="center">
  <img src="demo.gif" />
</p>

## Setup and Installation

Needs Node.js and Python 3. There is no `package.json`, so install the Node packages the server uses by hand, plus the Python packages for training:

```
git clone https://github.com/mrconter1/Claudio.git
cd Claudio
npm install express socket.io wav-decoder
pip install numpy pandas librosa tensorflow scikit-learn
node server.js
```

Then open `http://localhost:8000`.

Put your data in a `public/data` folder: one `.wav` file per recording with a `.label` file of the same name next to it.

## Features

- **Audio Visualization:** Show a sound file as a waveform.
- **Audio Annotation and Segmentation:** Mark segments on the waveform with labels.
- **Train Model:** Train a simple LSTM model (`train.py`) on the labelled files from the browser.

## Usage

1. Place `.wav` and `.label` files in `public/data`.
2. Select a file from the side navigation list.
3. Use the controls to play, pause, step back, step forward, and stop.
4. Annotate and label your sound files by clicking on the waveform. Labels can be adjusted or deleted.
5. Click "Train Model" to train the model; its output is shown in the page.

Status: an experiment from August 2023, not developed since.

## Future Enhancements

1. **Ability to support multiple categories:** Plan to extend the application to support multiple categories for a more diverse audio classification.
2. **Implement automated data augmentation:** Feature to enhance model performance by automatically generating new training data.
3. **Add Model Selection Control:** Provide users the ability to choose model characteristics like choosing different architecture and its variants.
4. **Add Audio Recording Feature in Web GUI:** Implement functionality that allows users to record audio directly in the web user interface and instantly test it against the model.
5. **Introduce an Evaluation Framework:** Plan to introduce a robust evaluation framework to gauge the model performance effectively.
6. **Make it easier to add new data:** Allow easier adding of new data.
7. **Encapsulation in a docker container:** Plan to encapsulate the entire application in a docker container for easy installation and deployment.
