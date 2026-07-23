# EE446 TinyML Lab 5 — Keyword Spotting

This repository contains the Lab 5 submission for keyword spotting on the Arduino Nano 33 BLE.

## Submission files

- `TinyML_Lab5_Google_Colab_Completed.ipynb` — completed software notebook
- `micro_speech_lab5.ino` and the accompanying `.cpp`/`.h` files — Arduino deployment sketch
- `micro_speech_lab5.zip` — compressed backup of the Arduino sketch
- `EE446_TinyML_Lab5_Report_Overleaf_Andrew_Tan.pdf` — answers to all five submission questions, including the Serial Monitor screenshot

## Result

The deployed INT8 TensorFlow Lite Micro model recognized both target keywords:

- `Heard yes (216)`
- `Heard no (207)`

The exported model is stored in `micro_features_model.cpp`, with `g_model_len = 19104` bytes.

## Student

Andrew Tan
