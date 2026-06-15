# Flutter TextField Widget Presentation

## Widget Description

This project demonstrates the **TextField widget** in Flutter using a simple real-world **student login screen** where users can enter an email and password.

## Real-World Use Case

The app simulates a student login page where students can enter login credentials before accessing a system.

## How to Run the Project

1. Clone the repository:

```bash
git clone YOUR_GITHUB_LINK_HERE
```

2. Open the project folder:

```bash
cd textfield_demo
```

3. Run the application:

```bash
flutter pub get
flutter run
```

Or run in Chrome:

```bash
flutter run -d chrome
```

## TextField Properties Demonstrated

### 1. hintText

This property displays placeholder text inside the TextField to guide users on what information to enter.

Example:

```dart
hintText: "Enter your student email"
```

### 2. keyboardType

This property changes the keyboard type depending on the expected input. In this project, it is set to email format for easier email entry.

Example:

```dart
keyboardType: TextInputType.emailAddress
```

### 3. obscureText

This property hides typed text for password security.

Example:

```dart
obscureText: true
```

## Screenshot of Final UI

![Student Login UI](screenshots/login_ui.png)

## Author

Esther Shimwa

Flutter Widget Presentation Assignment
