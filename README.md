# Pemaish 3.0

## Overview

This project is **Pemaish 3.0 (पैमाइश)**, a Hindi-first *Land Area Calculator* and unit conversion app that helps users measure irregular plots and convert between regional Indian and standard land units. The user inputs plot side lengths in feet and inches, and the app instantly calculates the total area and converts it across multiple units.

## Features

- Accepts plot side lengths directly in **feet and inches**.
- Supports **multi-sided and irregular plot** calculations (3-sided, 4-sided, and 5-sided plots).
- Features a simple, easy-to-read **Hindi interface** designed for everyday mobile use.
- Converts calculated area instantly across **Gaj**, **Kacha Bigha (816 gaj)**, **Custom Bigha**, **Square Feet**, **Square Meters**, and **Hectares**.
- Packaged as an installable **Android APK** for offline and on-the-go field use.

## How It Works

1. *Plot Selection:* The user selects the shape of the plot (3-sided triangle, 4-sided quadrilateral, or 5-sided pentagon).
2. *Input:* The user enters each side's length in feet and inches.
3. *Area Calculation:* The app applies geometric area formulas to calculate the exact total area of the plot.
4. *Unit Conversion:* The app outputs the result converted into local and standard land measurement units.

## Calculation & Conversion Logic

- Uses geometric formulas (such as Heron's formula for triangular/3-sided plots) to compute the area of irregular plots without rough averaging.
- Automatically converts feet-and-inches inputs into a single unit before calculation.
- Maps the calculated square footage into regional Indian units, including **Kacha Bigha (816 gaj)** and user-defined **Custom Bigha** values.

## Requirements

To run or use this project:

- **For Android Users:** Any Android smartphone supporting `.apk` installation.
- **For Web / Developers:** Any modern web browser (Chrome, Edge, Firefox) and a code editor to modify the files in `public/`.

## Repository Contents

- `public/` — Web app source files (HTML, CSS, and JavaScript).
- `Pemaish 3.0.apk` — Packaged, installable Android APK build.

## Installation

### Android (APK)
1. Download `Pemaish 3.0.apk` from this repository.
2. Open the file from your phone's **File Manager** or **Downloads** folder.
3. Enable **Install from Unknown Sources** if prompted, then tap **Install**.

### Web (Local)
1. Clone the repository: `git clone https://github.com/tejasraghav602/Pemaish-apk-build-to-convert.git`
2. Navigate to the project directory: `cd Pemaish-apk-build-to-convert`

## Usage

1. Open **Pemaish 3.0** on your Android device or launch the web app from the `public/` folder in your browser.
2. Choose the plot type you want to measure.
3. Enter the side lengths in **feet (फुट)** and **inches (इंच)**.
4. View the calculated area and converted land units.

## Example

*Input:*
- Plot Type: 3-Sided (Triangle)
- Side A: 30 ft 0 in
- Side B: 40 ft 0 in
- Side C: 50 ft 0 in

*Output:*
Calculated Area:
- Square Feet: 600 sq ft
- Gaj (Square Yard): ~66.67 gaj
- Square Meters: ~55.74 sq m
- Kacha Bigha (816 gaj): ~0.0817 bigha

## Future Enhancements

- Add support for saving and exporting past plot calculations as PDF or images.
- Add more regional Bigha and land unit presets for different Indian states.
- Include a visual diagram preview of the entered plot shape and dimensions.
- Publish the app directly on the Google Play Store for easier updates.

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Acknowledgments

- Built with **HTML, CSS, and JavaScript** for the web interface.
- Created by [Tejasvi Raghav](https://github.com/tejasraghav602).

Feel free to contribute to this project or suggest improvements!
