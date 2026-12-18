# 🔐 Password Checker

## 📌 Project Overview

The Password Checker is a simple and responsive web application built using HTML, Tailwind CSS, and JavaScript. This project allows users to enter a password and check whether it satisfies all the required password validation rules.

It provides a clean interface with a purple and blue gradient background, a white card layout, and a security shield icon. Users can easily understand which password requirements are completed and which requirements are still missing.

The main purpose of this project is to practice JavaScript functions, conditional statements, regular expressions, DOM manipulation, and basic frontend design.

---

## 🚀 Technologies Used

- **HTML5:** Used to create the webpage structure and elements.
- **Tailwind CSS:** Used for styling, spacing, colors, layouts, borders, shadows, and responsiveness.
- **JavaScript:** Used to validate passwords and dynamically update the webpage.
- **Remix Icons:** Used to display the security shield icon and requirement icons.

---

## 🎨 1. Webpage Design and Structure

The webpage contains the following sections:

### 1. Main Background
- Uses a full-screen layout.
- Displays a purple-to-blue gradient background.
- Uses Flexbox to center the password checker card.
- Includes padding to maintain spacing on smaller screens.

### 2. Password Checker Card
- A white container with a maximum width of `md`.
- Uses rounded corners and a shadow effect.
- Provides a clean and modern appearance.

### 3. Header Section
- Displays a security shield icon.
- Shows the heading "Password Checker".
- Includes a short description to guide users.

### 4. Password Input Field
- Allows users to enter their password.
- Uses `type="password"` to hide entered characters.
- Uses `maxlength="20"` to limit the password to 20 characters.
- Uses a focus effect to change the background and border appearance.

### 5. Character Counter
- Displays the current password length.
- Shows the character count in this format: `0 / 20`.
- Updates when the user clicks the Check Password button.

### 6. Check Password Button
- Uses a purple background.
- Includes a hover effect.
- Calls the JavaScript `checkPassword()` function when clicked.

### 7. Password Requirements
The webpage displays five validation rules:

1. Password must contain between 8 and 20 characters.
2. Password must contain at least one uppercase letter.
3. Password must contain at least one number.
4. Password must contain at least one special character.
5. Password must contain only allowed characters.

### 8. Result Message
- Displays a green success message when all conditions are satisfied.
- Displays a red error message when one or more conditions are not satisfied.
- Remains hidden when the password input is empty.

---

## ⚙️ 2. JavaScript Logic Explained Step by Step

JavaScript is the main functionality of this project. It checks the entered password against different conditions and updates the webpage using DOM manipulation.

### Step 1: Creating the `checkRule()` Function

```javascript
function checkRule(id, condition, style) {
    if (condition) {
        document.getElementById(id).className = style;
    } else {
        document.getElementById(id).className = "text-slate-500 text-sm mb-3";
    }
}
```

**Logic:**

This function is created to update the appearance of individual password requirements.

It accepts three parameters:

- `id`: Identifies the HTML element that needs to be updated.
- `condition`: Checks whether a particular password rule is satisfied.
- `style`: Contains the Tailwind CSS classes applied when the condition is true.

**Working:**

1. The function receives an element ID.
2. It checks the condition using an `if` statement.
3. If the condition is true, it applies the green text styling.
4. If the condition is false, it applies the default grey styling.

This function avoids writing the same styling logic repeatedly for all five requirements.

### Step 2: Creating the `checkPassword()` Function

```javascript
function checkPassword() {
    let password = document.getElementById("password").value;
}
```

**Logic:**

This function is responsible for checking the entered password.

- `document.getElementById("password")` selects the password input field.
- `.value` retrieves the value entered by the user.
- The entered value is stored inside the `password` variable.

### Step 3: Updating the Character Counter

```javascript
document.getElementById("count").innerHTML = password.length + " / 20";
```

**Logic:**

- `password.length` calculates the number of characters in the password.
- `innerHTML` updates the character counter.
- The current character count is displayed out of 20.

For example, if the password contains 10 characters, the counter displays `10 / 20`.

### Step 4: Checking Password Length

```javascript
checkRule("rule1", password.length >= 8 && password.length <= 20, "text-emerald-600 text-sm mb-3");
```

**Logic:**

- `password.length >= 8` checks whether the password contains at least 8 characters.
- `password.length <= 20` checks whether it contains no more than 20 characters.
- `&&` is the logical AND operator. Both conditions must be true.

If both conditions are true, the first requirement becomes green.

### Step 5: Checking Uppercase Letters

```javascript
checkRule("rule2", password.search(/[A-Z]/) >= 0, "text-emerald-600 text-sm mb-3");
```

**Logic:**

- `[A-Z]` represents uppercase English letters from A to Z.
- `.search()` searches for a matching character.
- If a matching character is found, it returns its position.
- If no matching character is found, it returns `-1`.

Therefore, `>= 0` means that at least one uppercase letter exists.

### Step 6: Checking Numbers

```javascript
checkRule("rule3", password.search(/[0-9]/) >= 0, "text-emerald-600 text-sm mb-3");
```

**Logic:**

- `[0-9]` represents numbers from 0 to 9.
- `.search()` checks whether the password contains a number.
- `>= 0` confirms that at least one number is present.

### Step 7: Checking Special Characters

```javascript
checkRule("rule4", password.search(/[!"#$%&'()*+,\-./:;<=>?@[\\\]^_`{|}~]/) >= 0, "text-emerald-600 text-sm mb-3");
```

**Logic:**

- The regular expression contains a list of allowed special characters.
- `.search()` checks whether at least one of these characters exists.
- If a special character is found, the condition becomes true.

### Step 8: Checking Allowed Characters

```javascript
checkRule("rule5", password.search(/[^a-zA-Z0-9!"#$%&'()*+,\-./:;<=>?@[\\\]^_`{|}~]/) == -1, "text-emerald-600 text-sm");
```

**Logic:**

This condition checks whether the password contains any character outside the allowed character list.

- `a-z` represents lowercase letters.
- `A-Z` represents uppercase letters.
- `0-9` represents numbers.
- The remaining characters represent allowed special characters.
- `^` inside the square brackets means NOT.
- `.search()` looks for a character that is not allowed.
- `== -1` means no invalid character was found.

If no invalid character exists, the condition becomes true.

### Step 9: Checking Whether the Input Is Empty

```javascript
if (password.length == 0) {
    document.getElementById("message").className = "hidden";
    document.getElementById("message").innerHTML = "";
}
```

**Logic:**

- Checks whether the password field is empty.
- If its length is zero, the result message is hidden.
- `innerHTML = ""` clears any previously displayed message.

### Step 10: Checking All Password Conditions

```javascript
else if (
    password.length >= 8 &&
    password.length <= 20 &&
    password.search(/[A-Z]/) >= 0 &&
    password.search(/[0-9]/) >= 0 &&
    password.search(/[!"#$%&'()*+,\-./:;<=>?@[\\\]^_`{|}~]/) >= 0 &&
    password.search(/[^a-zA-Z0-9!"#$%&'()*+,\-./:;<=>?@[\\\]^_`{|}~]/) == -1
) {
    // Success message
}
```

**Logic:**

This is the main validation condition of the project.

It checks all six conditions together using the logical AND (`&&`) operator.

Every condition must be true for the password to be considered valid.

If all conditions are satisfied, JavaScript displays the success message.

### Step 11: Displaying the Success Message

```javascript
document.getElementById("message").className = "mt-5 p-3 rounded-xl text-center text-sm bg-emerald-50 text-emerald-600 font-semibold";

document.getElementById("message").innerHTML = "Your password is valid!";
```

**Logic:**

- Changes the message container's CSS classes.
- Applies a light green background.
- Displays the success message in green text.

### Step 12: Displaying the Error Message

```javascript
else {
    document.getElementById("message").className = "mt-5 p-3 rounded-xl text-center text-sm bg-rose-50 text-rose-600 font-semibold";

    document.getElementById("message").innerHTML = "Your password does not meet all requirements.";
}
```

**Logic:**

If the password does not satisfy all validation conditions, the `else` block executes.

It changes the message container's styling to a light red background and displays an error message.

---

## 🔄 3. Complete Working Flow

The complete working process of the project is:

1. The user opens the Password Checker webpage.
2. The user enters a password in the input field.
3. The user clicks the Check Password button.
4. The `checkPassword()` function executes.
5. JavaScript retrieves the entered password.
6. The character counter gets updated.
7. Each password requirement is checked individually.
8. The `checkRule()` function updates the requirement styling.
9. JavaScript checks whether all password conditions are satisfied.
10. The webpage displays either a success or an error message.

---

## 🧠 4. JavaScript Concepts Used

| JavaScript Concept | Purpose |
|---|---|
| Functions | Organize reusable code |
| Variables | Store the entered password |
| `if` statement | Check individual conditions |
| `else if` | Check overall password validity |
| `else` | Display an error message |
| Logical AND (`&&`) | Check multiple conditions together |
| DOM Manipulation | Update HTML elements |
| `getElementById()` | Select HTML elements |
| `.value` | Get input field value |
| `.length` | Calculate password length |
| `.search()` | Search using regular expressions |
| Regular Expressions | Identify allowed and required characters |
| `className` | Change CSS classes |
| `innerHTML` | Update webpage content |

---

## 📱 5. Responsive Design

The webpage uses Tailwind CSS utility classes to maintain a responsive layout.

- `min-h-screen` provides full-screen minimum height.
- `flex` and `items-center` help align the card.
- `justify-center` centers the card horizontally.
- `w-full` makes the card use available width.
- `max-w-md` controls the maximum card width.
- `p-4` and `p-8` provide spacing.
- `rounded-3xl` creates rounded corners.
- `shadow-xl` adds a soft shadow.

The design adjusts to different screen sizes while maintaining a clean and readable interface.

---

## 🎯 6. Project Learning Outcomes

By creating this project, you can practice:

- Creating webpage layouts using HTML.
- Styling interfaces with Tailwind CSS.
- Writing reusable JavaScript functions.
- Understanding `if`, `else if`, and `else`.
- Working with logical operators.
- Understanding regular expressions.
- Using `.search()` and `.length`.
- Selecting and updating HTML elements.
- Dynamically changing CSS classes.
- Building a practical frontend validation project.

---

## ⚠️ 7. Important Security Note

This project is a frontend password validation practice application. It checks password rules in the browser but does not provide complete password security. A real authentication system should also validate passwords on the server and store passwords securely using appropriate password-hashing methods.

---

## 👨‍💻 Conclusion

The Password Checker is a beginner-friendly JavaScript project that combines HTML, Tailwind CSS, and JavaScript to create a functional password validation interface. It demonstrates how JavaScript can interact with HTML elements, check multiple conditions, use regular expressions, and dynamically update webpage styling and messages.

This project is useful for understanding the fundamentals of frontend development and improving practical JavaScript problem-solving skills.
