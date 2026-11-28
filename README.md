# 🌱 DTreaty — Plant Disease Diagnosis (Flutter)

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![TensorFlow Lite](https://img.shields.io/badge/TFLite-on--device-FF6F00?logo=tensorflow&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

**DTreaty detects plant diseases from a phone photo and tells the farmer what to do about it.** Point the camera at a leaf, and on-device AI identifies the disease, shows details and treatment, and logs the GPS location and weather — so crop problems get caught early, in the field, with no lab and no internet needed for the diagnosis itself.

> Final-year project (BS Computer Science, Karakoram International University). The Kivy original lives in [DTreaty-App-online](https://github.com/musharrafhamraz/DTreaty-App-online); the data/companion app is [FYP-Part-2](https://github.com/musharrafhamraz/FYP-Part-2).

## ✨ Features

- 📷 **Camera diagnosis** — snap a leaf photo; `tflite_v2` runs on-device inference
- 🩺 **Disease details + treatment** — common-disease pages and a treatment screen per diagnosis
- 📍 **GPS logging** — `fl_location` records where each diseased plant was found
- 🌦️ **Weather context** — weather services inform the diagnosis view
- 🔐 **Auth** — Firebase Auth with email and Google sign-in
- ☁️ **Cloud sync** — Firestore stores history and readings
- 🖼️ **Gallery + local cache** — `image_picker`, local data reader, `shared_preferences`

## 🛠️ Tech stack (verified from `pubspec.yaml`)

| Piece | What |
|---|---|
| Flutter / Dart | App framework (package `dtreatyflutter`) |
| camera, tflite_v2, image | On-device plant-disease inference |
| Firebase Auth, Cloud Firestore, google_sign_in | Auth + data |
| fl_location | GPS logging |
| http, json_annotation | Weather + network layer |
| lottie, flutter_spinkit, google_fonts | UI polish |
| internet_connection_checker_plus | Offline awareness |

## 🚀 How to run

```bash
git clone https://github.com/musharrafhamraz/FYP_FLutter.git
cd FYP_FLutter

flutter pub get
flutter run
```

**Firebase setup:** the app expects Firebase config (`lib/firebase_options.dart` is committed). To run against your own project, regenerate it with:

```bash
flutterfire configure
```

> Run on a real device — the camera + TFLite flow needs one.

## 📁 Project structure (verified)

```
FYP_FLutter/
├── lib/
│   ├── main.dart              # Entry point; routes /home, /camera
│   ├── inference_page.dart    # On-device inference screen
│   ├── pages/                 # splash, home, camera, disease details, treatment
│   ├── auth/                  # Login / signup (incl. Google sign-in)
│   ├── components/
│   ├── data_storage/          # Local data reader
│   ├── location/              # GPS services
│   ├── network/
│   ├── weather_services/
│   └── firebase_options.dart
├── assets/
└── pubspec.yaml
```

## 🤝 Contributing

Issues and pull requests welcome — especially a model card for the TFLite model (which diseases it covers, accuracy) and sample leaf photos for testing.
