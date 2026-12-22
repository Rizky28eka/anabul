<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Anabul: pet health clinic app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Anabul is a pet clinic interface. After a splash screen, the home page shows your pet, services such as consultation, vaccine and surgery, and veterinarians with their availability.

**Product form:** a mobile app for Android and iOS. It is a UI study with sample data, not a clinic service.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

This project practises a friendly, illustrated home page with simple models for doctors and services, using SVG icons and Feather icons.

## Features

**Clinic**
- Splash screen.
- Pet card on the home page.
- Services such as Consultation, Vaccine and Surgery.
- Veterinarian list with availability and See details.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Interface | flutter_svg, Google Fonts |

## Testing

No project tests yet.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/anabul.git
cd anabul
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
