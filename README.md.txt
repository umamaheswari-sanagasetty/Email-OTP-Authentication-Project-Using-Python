# Email OTP Authentication Using Python

## Project Overview

Email OTP Authentication is a Python-based application that generates a six-digit One-Time Password (OTP) and sends it to a user's email address using Gmail SMTP. The user must enter the received OTP to verify their email address.

This project demonstrates basic email authentication and automated email delivery using Python.

## Features

- OTP Generation: Generates a random six-digit OTP.
- Email Delivery: Sends the generated OTP to the specified email address.
- Email Authentication: Uses Gmail SMTP to establish a secure email connection.
- OTP Verification: Checks whether the entered OTP matches the generated OTP.
- User Input: Accepts the recipient's email address and OTP through the console.

## Technologies Used

- Python – Core programming language.
- Random Module – Generates random OTP digits.
- Math Module – Selects random digit positions.
- SMTP Library – Sends emails using Gmail's SMTP server.

## Python Concepts Used

- Loops (for and while)
- Conditional Statements (if-else)
- String Manipulation
- Random Number Generation
- User Input and Output
- SMTP Email Integration

## How It Works

1. The application generates a random six-digit OTP.
2. It connects to Gmail's SMTP server.
3. The application authenticates the sender's email account.
4. The generated OTP is sent to the recipient's email address.
5. The user enters the received OTP.
6. The application compares the entered OTP with the generated OTP.
7. It displays whether the OTP is correct or incorrect.

## Installation

No additional third-party Python packages are required.

Python's built-in modules are used:
- random
- math
- smtplib

## Email Configuration

The project uses Gmail SMTP with the following configuration:

- SMTP Server: smtp.gmail.com
- Port: 587
- Connection Security: STARTTLS

Security Note: Use a Gmail App Password or another secure authentication method. Never hardcode email passwords or API credentials in your source code.

## How to Run the Project

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Make sure Python is installed.
4. Configure your Gmail credentials securely.
5. Run the Python file:

bash
python email_otp_authentication.py


6. Enter the recipient's email address.
7. Check the email inbox for the OTP.
8. Enter the OTP to verify authentication.

## Future Enhancements

- Add OTP expiration time.
- Limit the number of incorrect OTP attempts.
- Add a resend OTP option.
- Use Python's secrets module for secure OTP generation.
- Add proper email and input validation.
- Display clear success and failure messages.

## Author

Developed as a Python project to understand random OTP generation, email integration and basic authentication mechanisms.