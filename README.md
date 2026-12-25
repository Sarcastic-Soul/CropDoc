# CropDoc

An Android app that names a crop disease from a photo of a leaf and suggests a treatment, with no internet needed.

[Download APK](https://github.com/Sarcastic-Soul/CropDoc/releases/latest) · [Demo video (2:18)](https://github.com/Sarcastic-Soul/CropDoc/releases/download/v1.0.0/CropDoc-demo.mp4) · [Devpost](https://devpost.com/software/cropdoc-pcnmez) · [Tech notes](docs/TECHNICAL.md)

[![Release](https://img.shields.io/github/v/release/Sarcastic-Soul/CropDoc)](https://github.com/Sarcastic-Soul/CropDoc/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

![CropDoc on an Android phone, diagnosing a diseased leaf and showing the treatment](docs/cover.png)

## Demo

[Watch the demo video](https://github.com/Sarcastic-Soul/CropDoc/releases/download/v1.0.0/CropDoc-demo.mp4) (2 minutes 18 seconds).

## Why it is interesting

- **The diagnosis runs on the phone.** A MobileNetV2 model covers 38 classes (26 diseases and 12 healthy) across 14 crops.
- **An AI assistant that also works offline.** SmolLM2-360M runs through `llama.rn`, grounded in the app's treatment data, with voice input and spoken answers.
- **From diagnosis to dose.** It works out how much product and water to mix, and reads a pesticide label with on-device OCR.
- **11 languages**, including Hindi, Bengali and Urdu.
- Built for **NextStep Hacks 2026** (theme *Earth Forward*, Machine Learning / AI track).

## Why it exists

Farmers who cannot tell one leaf disease from another often spray broad-spectrum chemicals. That costs money, harms soil and water, and often misses the real problem. Most diagnosis apps need a good data connection, and many fields do not have one. CropDoc names the disease on the phone so farmers can spray less and spray the right thing.

## How it works

```
Photo
  │  crop & resize to 224×224, normalize
  ▼
MobileNetV2 (TFLite, on-device) ──► disease + confidence
  │
  ├──► Treatment steps         11 languages, offline
  ├──► Dosage + label OCR      ML Kit, offline
  ├──► Ask assistant           SmolLM2 via llama.rn, offline
  └──► Gemini second opinion   optional, online only
```

- **Classifier:** MobileNetV2 fine-tuned on PlantVillage, converted from PyTorch to TFLite. It is a [published Hugging Face checkpoint](https://huggingface.co/linkanjarad/mobilenet_v2_1.0_224-plant-disease-identification) whose model card reports 95.4% evaluation accuracy. That is not a field measurement.
- **Assistant:** SmolLM2-360M through `llama.rn`, with vector search over the treatment data to ground its answers.
- **Speech:** Whisper tiny through `whisper.rn` for voice input, and the phone's own text-to-speech for replies.
- The diagnosis model ships with the app. The assistant (~370 MB) and speech model (~78 MB) are **optional one-time downloads**.

Built with Expo SDK 57, React Native 0.86, TypeScript and SQLite.

## Features

- **Instant offline diagnosis** with a confidence score and treatment steps
- **Batch field scanning:** scan leaf after leaf, then get the worst finding and a count for each disease
- **Plot tracking:** tag scans by plot (for example *North Field - Row 3*) and see whether it is improving
- **Dosage calculator:** by plot size (m², ha or acres) or plant count
- **Label scanner:** on-device OCR reads a pesticide label and checks its dose against the typical rate
- **Ask:** the offline assistant; you can attach any past scan to a question
- **Voice in and out:** ask out loud and hear the answers
- **11 languages:** English, Hindi, Spanish, Mandarin, Portuguese, Bengali, Indonesian, Swahili, Vietnamese, French and Urdu (right to left)
- **Optional Gemini second opinion** when you are online, using your own key

**Supported crops:** Apple, Bell pepper, Blueberry, Cherry, Corn, Grape, Orange, Peach, Potato, Raspberry, Soybean, Squash, Strawberry, Tomato

## Install

Download the latest APK from [Releases](https://github.com/Sarcastic-Soul/CropDoc/releases/latest) and open it on your phone. You will need to allow installs from your browser or file manager. It needs an arm64 Android phone, which covers almost every modern one.

## Build from source

Android only. CropDoc uses native modules, so it **will not run in Expo Go**: you need a development build.

```sh
git clone https://github.com/Sarcastic-Soul/CropDoc.git
cd CropDoc
npm install

npm run android:lite     # build and install on a USB-connected phone (uses fewer resources; needs systemd)
# or: npx eas build --profile development --platform android

npm run start            # start Metro, then open the app on your phone
```

The first build is slow because `whisper.rn` compiles whisper.cpp from source.

## Screenshots

### Diagnosis & tracking

| Diagnosis | Treatment | History | Plot progress |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/03-diagnosis.png" width="180" /> | <img src="docs/screenshots/04-treatment.png" width="180" /> | <img src="docs/screenshots/02-history.png" width="180" /> | <img src="docs/screenshots/05-plot-progress.png" width="180" /> |

### Offline vs. Gemini second opinion

| Offline only (always available) | With Gemini (online, optional) |
| :---: | :---: |
| <img src="docs/screenshots/04-treatment.png" width="240" /> | <img src="docs/screenshots/15-diagnosis-gemini.png" width="240" /> |
| Diagnosis + standard treatment steps | Checks the photo, explains the spread, adds tailored tips |

### Dosage calculator

| By plot area | By plant count |
| :---: | :---: |
| <img src="docs/screenshots/06-dosage-area.png" width="200" /> | <img src="docs/screenshots/07-dosage-plants.png" width="200" /> |

### Ask: offline AI assistant

| Answer | Attach a scan | Scan-aware answer | Chat history |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/08-ask-answer.png" width="180" /> | <img src="docs/screenshots/09-ask-attach-picker.png" width="180" /> | <img src="docs/screenshots/10-ask-attached-scan.png" width="180" /> | <img src="docs/screenshots/11-ask-chat-history.png" width="180" /> |

### Languages & settings

| Hindi | Language picker | Settings |
| :---: | :---: | :---: |
| <img src="docs/screenshots/14-diagnosis-hindi.png" width="180" /> | <img src="docs/screenshots/13-language-picker.png" width="180" /> | <img src="docs/screenshots/12-settings.png" width="180" /> |

## Project structure

```
src/app/          screens: tabs (Home, History, Dosage, Ask), result, camera, plot, settings
src/components/   shared UI
src/lib/model/    preprocessing, TFLite inference, labels, treatments
src/lib/llm/      chat model download, engine, embeddings, retrieval
src/lib/stt/      Whisper speech-to-text
src/lib/dosage/   dose maths and label OCR
src/lib/i18n/     translations
assets/model/     model.tflite + per-language treatment data
```

## Privacy and limitations

- Photos, history and chats **stay on the phone**. The network is used for the optional model downloads, app update checks, and Gemini, which gets a photo only when you tap *Ask Gemini*.
- You bring your own Gemini key. It is stored encrypted with the Android Keystore and never bundled with the app.
- The model was trained on single leaves against plain backgrounds, so photograph one leaf that fills the frame.
- Dosage figures are **typical label rates**. Always follow the label on your product.
- The 360M-parameter assistant can make mistakes. Check important decisions with an agricultural extension officer.
- The translations are machine-generated and have not been reviewed by native speakers.

Implementation details are in [docs/TECHNICAL.md](docs/TECHNICAL.md). Released under the [MIT License](LICENSE).
