

This project is a web-based **Factorial-Calculator-App** that computes the factorial of a given number. 
It's built with HTML for the structure, CSS for the styling, and JavaScript for the core logic.
The calculator has a simple, user-friendly interface that includes an input field, a "Get Factorial" button, and a display area for the result.
A unique feature is the inclusion of a sound effect that plays for invalid inputs.



### **Key Features**

#### **1. HTML Structure (`index.html`)**
* **Container**: The main `div` with class `.container` centers all the content on the page, including the title and the input box.
* **Input and Button**: The calculator interface consists of an input field (`#num`) for the user to enter a number and a button (`#btn`) to trigger the calculation.
* **Output**: An empty `h3` element with the id `output` is where the calculated factorial or an error message will be displayed.
* **Script Link**: The `app.js` file is linked at the bottom of the body to handle all the functionality.

#### **2. CSS Styling (`style.css`)**
* **Layout**: The `.container` uses **Flexbox** to center the content both vertically and horizontally on the page.
* **Header**: The `h1` element has a dark blue background with white text, providing a clear title for the application.
* **Input and Button**: Both the input field and the button are styled for a cohesive look. The button has a bright pink background and a **hover effect** that smoothly transitions to a dark gray color.
* **Output**: The `#output` element is centered and has a large font size to make the result easy to read.

#### **3. JavaScript Logic (`app.js`)**
* **Event Listener**: A `click` event listener is attached to the `#btn` button, which calls the `getFact()` function.
* **`getFact()` Function**: This function retrieves the user's input, converts it to a number, and calls the `fact()` function to calculate the factorial. It also handles displaying the result or an error message in the `#output` element.
* **`fact()` Function**: This is a **recursive function** that calculates the factorial of a number.
    * If the input is `0`, it returns `1`.
    * If the input is a positive number, it multiplies the number by the factorial of the number minus one (`num * fact(num - 1)`).
    * If the input is a negative number, it calls the `playSound()` function and returns the string "Do Not Play With Me!" as an error message.
* **`playSound()` Function**: This function creates a new `Audio` object and plays a `beep.mp3` sound file, which serves as an alert for invalid input.
