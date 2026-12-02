# Ex04 Simple Calculator - React Project
## Date:14-03-2026
## Name : PARVEEN SULTHANA J
## Reg No : 212224040233

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM
```
APP.css


* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #dbeafe, #93c5fd);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.calculator {
  background: white;
  padding: 25px;
  border-radius: 15px;
  width: 320px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.2);
}

h2 {
  text-align: center;
  margin-bottom: 20px;
  color: #1e40af;
}

input {
  width: 100%;
  height: 60px;
  margin-bottom: 15px;
  text-align: right;
  font-size: 25px;
  padding: 10px;
  border: 2px solid #bfdbfe;
  border-radius: 8px;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

button {
  height: 55px;
  border: none;
  border-radius: 8px;
  font-size: 20px;
  background: #eff6ff;
  cursor: pointer;
  transition: 0.2s;
}

button:hover {
  background: #bfdbfe;
}

.operator {
  background: #93c5fd;
  color: #1e3a8a;
}

.clear {
  background: #fca5a5;
  color: #7f1d1d;
}

.equal {
  background: #2563eb;
  color: white;
  grid-column: span 2;
}

.equal:hover {
  background: #1d4ed8;
}
```

```
APP.jsx

import React, { useState } from "react";
import "./App.css";

function App() {
  const [display, setDisplay] = useState("");

  const handleClick = (value) => {
    setDisplay(display + value);
  };

  const clearDisplay = () => {
    setDisplay("");
  };

  const deleteLast = () => {
    setDisplay(display.slice(0, -1));
  };

  const calculate = () => {
    try {
      if (!/^[0-9+\-*/.() ]+$/.test(display)) {
        setDisplay("Error");
        return;
      }

      const result = Function('"use strict"; return (' + display + ')')();

      setDisplay(
        Number.isFinite(result) ? String(result) : "Error"
      );
    } catch {
      setDisplay("Error");
    }
  };

  return (
    <div className="calculator">
      <h2>Simple Calculator</h2>

      <input
        type="text"
        value={display}
        readOnly
        placeholder="0"
      />

      <div className="buttons">
        <button onClick={clearDisplay} className="clear">AC</button>
        <button onClick={deleteLast} className="operator">DEL</button>
        <button onClick={() => handleClick("%")} className="operator">%</button>
        <button onClick={() => handleClick("/")} className="operator">÷</button>

        <button onClick={() => handleClick("7")}>7</button>
        <button onClick={() => handleClick("8")}>8</button>
        <button onClick={() => handleClick("9")}>9</button>
        <button onClick={() => handleClick("*")} className="operator">×</button>

        <button onClick={() => handleClick("4")}>4</button>
        <button onClick={() => handleClick("5")}>5</button>
        <button onClick={() => handleClick("6")}>6</button>
        <button onClick={() => handleClick("-")} className="operator">−</button>

        <button onClick={() => handleClick("1")}>1</button>
        <button onClick={() => handleClick("2")}>2</button>
        <button onClick={() => handleClick("3")}>3</button>
        <button onClick={() => handleClick("+")} className="operator">+</button>

        <button onClick={() => handleClick("0")}>0</button>
        <button onClick={() => handleClick(".")}>.</button>
        <button onClick={calculate} className="equal">=</button>
      </div>
    </div>
  );
}

export default App;


```


## OUTPUT
![alt text](src/image.png)
## RESULT
The program for developing a simple calculator in React.js is executed successfully.
