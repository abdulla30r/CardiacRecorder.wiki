# Welcome to the CardiacRecorder wiki!

## Table of Contents
- [Installation](#installation)
- [Getting Started](#getting-started)
- [User Interface](#user-interface)
- [Measurement Data](#measurement-data)
- [Functionality](#functionality)
- [Data Management](#data-management)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Release Notes](#release-notes)

## Installation

To download and run the CardiacRecorder app from GitHub, follow these steps:

1. **Clone the repository** from GitHub to your local machine using Git command-line or a Git GUI tool. Open your terminal or Git Bash and run the following command:

git clone https://github.com/yourusername/CardiacRecorder.git


## Getting Started

If you're a new user, you need to register an account to access the app's features. Follow these steps to get started:

1. Launch the app on your device.
2. Tap on the **Register** button.
3. Enter your details, including username, email, and password.
4. Tap on **Register** to create your account.
5. After registration, you can log in using your credentials.

## UML Diagram
<img src="https://github.com/abdulla30r/CardiacRecorder/blob/master/UML.jpeg"/>

## User Interface

The CardiacRecorder app provides a user-friendly interface with the following main screens and components:

1. **Home Screen:** Displays an overview of the app and provides quick access to measurement records.

2. **Measurement List:** Shows a list of recorded measurements, including date, time, systolic pressure, diastolic pressure, heart rate, and comment.

3. **Add Measurement:** Allows users to enter new measurement data, including all the necessary fields.

4. **Edit Measurement:** Enables users to view and modify the details of an existing measurement.

## Measurement Data

Each measurement recorded in the CardiacRecorder app includes the following fields:

- **Date Measured:** Represents the date when the measurement was taken in dd-mm-yyyy format.
- **Time Measured:** Represents the time of the measurement in hh:mm format.
- **Systolic Pressure:** Represents the systolic blood pressure in mm Hg (non-negative integer).
- **Diastolic Pressure:** Represents the diastolic blood pressure in mm Hg (non-negative integer).
- **Heart Rate:** Represents the heart rate in beats per minute (non-negative integer).
- **Comment:** Represents an optional textual comment, up to 20 characters long.

## Functionality

The CardiacRecorder app provides the following functionalities:

- **Show a List of Measurements:** Users can view a list of recorded measurements, sorted by date and time.
- **Add a New Measurement:** Users can add a new measurement, filling in all the necessary fields.
- **View and Edit Measurement Details:** Users can view and edit the details of an existing measurement, including modifying any field.
- **Delete a Measurement:** Users can delete a measurement from the list.
- **Highlight Unusual Blood Pressures:** The app highlights or flags measurements with blood pressures outside the normal range (systolic: 90-140, diastolic: 60-90).

## Data Management

The CardiacRecorder app securely stores measurement data on the user's device. It does not require an internet connection to function, ensuring privacy and data control. The app does not synchronize data across devices or offer backup options.

## Troubleshooting

If you encounter any issues while using the CardiacRecorder app, please try the following troubleshooting steps:

1. Ensure that you have the latest version of the app installed.
2. Check your device's internet connectivity if any features require accessing online resources.
3. Restart theapp and try the action again.
4. If the problem persists, contact our support team at support@example.com for further assistance.

## FAQ

**Q: Can I leave the comment field blank when adding a measurement?**

A: Yes, the comment field is optional. You can leave it blank if you don't have any additional comments to add.

**Q: How can I delete a measurement?**

A: To delete a measurement, go to the Measurement List screen, find the measurement you want to delete, and swipe left or long-press on the measurement. A delete option will appear, allowing you to remove the measurement from the list.

**Q: What happens if a blood pressure measurement falls outside the normal range?**

A: Unusual blood pressures that fall outside the normal range (systolic: 90-140, diastolic: 60-90) are highlighted or flagged in the app, making them easily identifiable.

## Release Notes

### Version 1.0.0
- Initial release of the CardiacRecorder app.
- Users can record and track blood pressure and heart rate measurements.
- Basic functionalities include adding, viewing, editing, and deleting measurements.
- Unusual blood pressures are highlighted or flagged for easy identification.
