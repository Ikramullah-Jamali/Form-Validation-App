# 📋 Flutter Form Validation App

A simple Flutter application that demonstrates **Form Validation** using `TextFormField`, `Form`, `GlobalKey`, and `TextEditingController`.

The app collects:

* 👤 Name
* 📞 Phone Number
* 📧 Email Address
* 🎓 Qualification

and validates user input before submission.

---

## ✨ Features

* ✅ Name validation
* ✅ Phone number validation (11 digits)
* ✅ Email validation
* ✅ Qualification validation
* ✅ Uses `GlobalKey<FormState>`
* ✅ Uses `TextEditingController`
* ✅ Displays validation messages for invalid input
* ✅ Prints user data in the console after successful validation

---

## 📱 App Preview

The application contains a simple job portal form where users enter their information and click the **Apply** button.

### Fields Included

1. Name
2. Phone Number
3. Email Address
4. Qualification

---

## 🛠️ Technologies Used

* Flutter
* Dart
* Material Design Widgets

---

## 📂 Project Concepts

This project demonstrates:

* StatefulWidget
* Form Widget
* Form Validation
* TextFormField
* GlobalKey
* TextEditingController
* InputDecoration
* ElevatedButton

---

## ▶️ How It Works

1. User enters information in all fields.
2. When **Apply** is pressed:

   * The form validation runs.
   * If any field is invalid, an error message is shown.
   * If all fields are valid, the entered data is printed in the console.

---

## 📌 Validation Rules

### 👤 Name

* Cannot be empty.

### 📞 Phone Number

* Cannot be empty.
* Must contain exactly 11 digits.

### 📧 Email

* Cannot be empty.
* Must contain `@`.

### 🎓 Qualification

* Cannot be empty.

---

## 🚀 Run the Project

```bash
flutter pub get
flutter run
```

---

## 📸 Output

### Valid Submission

```text
Your Name: Ahmed
Your phone number: 03123456789
Your Email: ahmed@gmail.com
Your password: BS Computer Science
```

### Invalid Submission

```text
Please Enter Your Name
Please Enter Phone Number
Invalid Email Address
Please Enter Your Qualification
```

---

## 👨‍💻 Author : Ikramullah Jamali
