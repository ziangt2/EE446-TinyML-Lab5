# EE446 TinyML Lab 5 — Keyword Spotting

This repository contains the Lab 5 submission for keyword spotting on the Arduino Nano 33 BLE.

## Required files

- `TinyML_Lab5_Google_Colab_Completed.ipynb` — completed software notebook
- `Arduino/micro_speech_lab5/` — Arduino sketch used for deployment
- `EE446_TinyML_Lab5_Report_Andrew_Tan.pdf` — answers to the five submission questions, including the Serial Monitor result

## Result

The deployed INT8 TensorFlow Lite Micro model recognized both target keywords:

- `Heard yes (216)`
- `Heard no (207)`

The quantized model size was 19,104 bytes.

## Student

Andrew Tan
