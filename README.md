# Aircraft Damage Classification & Image Captioning

**Score: 25/25 (100%) — IBM AI Engineering Final Project**

## Overview
This project classifies aircraft damage from images using transfer learning with VGG16, and generates image captions/summaries using the BLIP transformer model.

## Tasks Completed
| Task | Description |
|------|-------------|
| 1 | Validation data generator (ImageDataGenerator) |
| 2 | Test data generator |
| 3 | Load pre-trained VGG16 (ImageNet weights, feature extraction) |
| 4 | Compile model (Adam, binary crossentropy) |
| 5 | Train model — 5 epochs, ~71.5% accuracy |
| 6 | Plot training & validation accuracy curves |
| 7 | Visualize predictions vs true labels |
| 8 | Helper function using custom Keras BLIP layer |
| 9 | Generate image caption with BLIP |
| 10 | Generate image summary with BLIP |

## Tech Stack
- **TensorFlow / Keras** — VGG16 transfer learning
- **PyTorch + Hugging Face Transformers** — BLIP image captioning
- **Dataset** — [Aircraft Damage Detection (Roboflow)](https://universe.roboflow.com/youssef-donia-fhktl/aircraft-damage-detection-1j9qk) — dent vs crack classification
- **Model** — `Salesforce/blip-image-captioning-base`

## Results
- **Test Accuracy:** ~71.5%
- **Caption:** *"this is a picture of a plane that was sitting on the ground in a field"*
- **Summary:** *"this is a detailed photo showing the damage to the fuselage of the aircraft"*

## Author
Eduardo San Martin Wu
