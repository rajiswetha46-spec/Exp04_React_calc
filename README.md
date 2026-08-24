# Ex04 Simple Calculator - React Project
### Date: 22/08/2026
### Name: SWETHA R
### Reg No: 212225100055

## Aim:
To develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM:
### STEP 1
Create a React App.
### STEP 2
Open a terminal and run:

npx create-react-app simple-calculator
cd simple-calculator
npm start

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.
### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).
### STEP 5
Create a new file Calculator.css in src/ and add the styling.
### STEP 6
Open src/App.js and modify it.
### STEP 7
Start the development server. npm start

Open http://localhost:3000/ in the browser.

### STEP 8

Test the calculator by entering numbers and operations.

Fix styling issues and refine content placement.

### STEP 9
Deploy the website.

Upload to GitHub Pages for free hosting.

## Program:
### App.js:
```
import { useState } from "react";
import "./App.css";

function App() {
  const [display, setDisplay] = useState("");

  const handleClick = (value) => {
    setDisplay(display + value);
  };

  const calculate = () => {
    try {
      const result = eval(display);
      setDisplay(result.toString());
    } catch {
      setDisplay("Error");
    }
  };

  const clearDisplay = () => {
    setDisplay("");
  };

  const deleteLast = () => {
    setDisplay(display.slice(0, -1));
  };

  return (
    <div className="calculator-container">

      <h1>Calculator</h1>

      <div className="calculator">

        <input
          type="text"
          value={display}
          readOnly
          placeholder="0"
        />

        <div className="buttons">

          <button onClick={clearDisplay}>C</button>
          <button onClick={deleteLast}>⌫</button>
          <button onClick={() => handleClick("%")}>%</button>
          <button onClick={() => handleClick("/")}>÷</button>

          <button onClick={() => handleClick("7")}>7</button>
          <button onClick={() => handleClick("8")}>8</button>
          <button onClick={() => handleClick("9")}>9</button>
          <button onClick={() => handleClick("*")}>×</button>

          <button onClick={() => handleClick("4")}>4</button>
          <button onClick={() => handleClick("5")}>5</button>
          <button onClick={() => handleClick("6")}>6</button>
          <button onClick={() => handleClick("-")}>−</button>

          <button onClick={() => handleClick("1")}>1</button>
          <button onClick={() => handleClick("2")}>2</button>
          <button onClick={() => handleClick("3")}>3</button>
          <button onClick={() => handleClick("+")}>+</button>

          <button onClick={() => handleClick("0")}>0</button>
          <button onClick={() => handleClick(".")}>.</button>
          <button onClick={calculate}>=</button>

        </div>

      </div>

    </div>
  );
}

export default App;
```

### App.css:
```
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: Arial, sans-serif;

  background: linear-gradient(
    135deg,
    #0f172a,
    #172554,
    #312e81
  );

  display: flex;
  justify-content: center;
  align-items: center;
}

.calculator-container {
  text-align: center;
}

.calculator-container h1 {
  color: #67e8f9;
  font-size: 42px;
  margin-bottom: 20px;
  letter-spacing: 3px;

  text-shadow: 0 0 20px rgba(103, 232, 249, 0.7);
}

.calculator {
  width: 330px;
  padding: 25px;

  background: rgba(15, 23, 42, 0.95);

  border: 1px solid #38bdf8;
  border-radius: 25px;

  box-shadow:
    0 0 30px rgba(56, 189, 248, 0.25),
    0 20px 60px rgba(0, 0, 0, 0.5);
}

input {
  width: 100%;
  height: 70px;

  border: 1px solid #334155;
  outline: none;
  border-radius: 15px;

  margin-bottom: 20px;
  padding: 15px;

  background: #020617;
  color: #67e8f9;

  font-size: 30px;
  text-align: right;

  box-shadow: inset 0 0 15px rgba(56, 189, 248, 0.15);
}

input::placeholder {
  color: #64748b;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}

button {
  height: 60px;

  border: 1px solid #334155;
  border-radius: 15px;

  background: #1e293b;
  color: #f8fafc;

  font-size: 21px;
  font-weight: bold;

  cursor: pointer;

  transition: all 0.2s ease;
}

button:hover {
  transform: translateY(-3px);

  background: #0891b2;
  color: white;

  box-shadow: 0 0 18px rgba(34, 211, 238, 0.6);
}

button:active {
  transform: scale(0.94);
}

/* Operators */

button:nth-child(4),
button:nth-child(8),
button:nth-child(12),
button:nth-child(16) {
  background: #312e81;
  color: #c4b5fd;

  border-color: #6366f1;
}

button:nth-child(4):hover,
button:nth-child(8):hover,
button:nth-child(12):hover,
button:nth-child(16):hover {
  background: #6366f1;
  color: white;
}

/* Clear */

button:first-child {
  background: #7f1d1d;
  color: #fecaca;
}

button:first-child:hover {
  background: #ef4444;
  color: white;
}

/* Equal */

button:nth-child(19) {
  background: #06b6d4;
  color: #ffffff;

  border-color: #67e8f9;

  box-shadow: 0 0 15px rgba(34, 211, 238, 0.4);
}

button:nth-child(19):hover {
  background: #22d3ee;

  box-shadow: 0 0 25px rgba(34, 211, 238, 0.8);
}
```

## Output:
<img width="604" height="866" alt="Screenshot 2026-08-24 153632" src="https://github.com/user-attachments/assets/9aa26746-ffbb-4abe-b744-5599cb6ef846" />

## Result:
The program for developing a simple calculator in React.js is executed successfully.
