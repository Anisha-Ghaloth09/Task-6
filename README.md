# Contact Form with JavaScript Validation

## Project Overview

This project demonstrates how to create a **Contact Form** with **client-side validation** using HTML, CSS, and JavaScript. The form validates user inputs before submission by checking that the **Name**, **Email**, and **Message** fields are correctly filled. Error messages are displayed for invalid inputs, and a success message is shown when the form is completed correctly.

---

## Objective

The objective of this project is to:

- Build a contact form using HTML.
- Style the form using CSS.
- Validate user inputs with JavaScript.
- Display user-friendly error and success messages.
- Prevent form submission if validation fails.
- Learn the basics of form handling and regular expressions (Regex).

---

## Tools Used

- HTML5
- CSS3
- JavaScript (ES6)
- Visual Studio Code
- Google Chrome Browser

---

## Project Structure

```
Contact-Form-Validation/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

---

## Features

- Responsive contact form layout
- Name field validation
- Email validation using Regex
- Message field validation
- Error messages displayed below each input
- Success message after valid submission
- Prevents invalid form submission
- Clears form after successful validation

---

## Form Fields

The contact form includes the following fields:

- **Name**
- **Email**
- **Message**
- **Submit Button**

---

## Validation Rules

### Name
- Cannot be empty.
- Leading and trailing spaces are ignored.

### Email
- Cannot be empty.
- Must follow a valid email format.
- Uses Regular Expression (Regex) for validation.

Example of valid email:

```
example@gmail.com
```

### Message
- Cannot be empty.
- Must contain text.

---

## Email Validation Regex

```javascript
/^[^\s@]+@[^\s@]+\.[^\s@]+$/
```

---

## How to Run

1. Download or clone the project.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` in any modern web browser.
4. Fill in the form and click the **Submit** button.
5. Observe validation messages based on the entered data.

---

## Testing

Test the following scenarios:

- Submit with all fields empty.
- Enter only spaces in the fields.
- Enter an invalid email (e.g., `abc@`).
- Enter special characters in the message.
- Enter valid Name, Email, and Message.
- Confirm that the success message appears and the form resets.

---

## Expected Output

- Error messages appear below invalid fields.
- Form submission is prevented when validation fails.
- A success message is displayed when all inputs are valid.
- No actual data is sent to a server (client-side validation only).

---

## Learning Outcomes

After completing this project, you will understand:

- HTML forms
- CSS form styling
- JavaScript event handling
- Client-side validation
- Regular Expressions (Regex)
- User feedback messages
- Preventing invalid form submission

---

## Future Enhancements

- Connect the form to a backend server.
- Store submitted data in a database.
- Add phone number validation.
- Implement CAPTCHA for spam protection.
- Add character counters for the message field.
- Improve accessibility with ARIA attributes.

---

## Author

**Name:** Rajeev Singh Ghaloth

---

## License

This project is developed for educational and learning purposes.
