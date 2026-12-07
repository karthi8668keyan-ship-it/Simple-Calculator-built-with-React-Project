# Ex04 Simple Calculator - React Project
## Date:14-03-2026
## Name : KARTHIKEYAN A
## Reg No : 212225230131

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
### APP.jsx
```jsx
import { useState } from 'react'

const rows = [
  ['C', '⌫', '%', '÷'],
  ['7', '8', '9', '×'],
  ['4', '5', '6', '−'],
  ['1', '2', '3', '+'],
  ['0', '.', '='],
]

const operators = ['+', '−', '×', '÷']

function compute(a, op, b) {
  const x = parseFloat(a)
  const y = parseFloat(b)
  if (op === '+') return x + y
  if (op === '−') return x - y
  if (op === '×') return x * y
  if (op === '÷') return y === 0 ? NaN : x / y
  return y
}

function format(n) {
  if (!Number.isFinite(n)) return 'Error'
  return String(parseFloat(n.toFixed(10)))
}

export default function App() {
  const [current, setCurrent] = useState('0') // number being typed
  const [previous, setPrevious] = useState(null) // first number
  const [op, setOp] = useState(null) // chosen operator
  const [fresh, setFresh] = useState(false) // next digit starts a new number

  function clearAll() {
    setCurrent('0')
    setPrevious(null)
    setOp(null)
    setFresh(false)
  }

  function press(key) {
    if (key === 'C') return clearAll()
    if (current === 'Error' && key !== 'C') return clearAll()

    if (key === '⌫') {
      if (fresh) return
      setCurrent(current.length > 1 ? current.slice(0, -1) : '0')
      return
    }

    if (key === '%') {
      setCurrent(format(parseFloat(current) / 100))
      return
    }

    if (operators.includes(key)) {
      // chain: 2 + 3 + ... calculates 2 + 3 first
      if (op && !fresh) {
        const result = format(compute(previous, op, current))
        setPrevious(result)
        setCurrent(result)
      } else {
        setPrevious(current)
      }
      setOp(key)
      setFresh(true)
      return
    }

    if (key === '=') {
      if (!op) return
      setCurrent(format(compute(previous, op, current)))
      setPrevious(null)
      setOp(null)
      setFresh(true)
      return
    }

    // digits and decimal point
    if (key === '.') {
      if (fresh) {
        setCurrent('0.')
        setFresh(false)
      } else if (!current.includes('.')) {
        setCurrent(current + '.')
      }
      return
    }

    if (fresh || current === '0') {
      setCurrent(key)
      setFresh(false)
    } else {
      setCurrent(current + key)
    }
  }

  const typeOf = (k) =>
    k === '=' ? 'equals' : operators.includes(k) ? 'op' : 'C⌫%'.includes(k) ? 'fn' : 'num'

  return (
    <main className="page">
      <div className="calc">
        <h1 className="title">Calculator</h1>

        <div className="screen">
          <div className="small">{previous !== null ? `${previous} ${op}` : ' '}</div>
          <div className="big">{current}</div>
        </div>

        <div className="keys">
          {rows.flat().map((k) => (
            <button
              key={k}
              className={`key ${typeOf(k)} ${k === '0' ? 'wide' : ''}`}
              onClick={() => press(k)}
            >
              {k}
            </button>
          ))}
        </div>
      </div>
    </main>
  )
}
```
### APP.css
```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Segoe UI', system-ui, sans-serif;
  background: #f3ede2;
}

.page {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 16px;
}

.calc {
  width: 100%;
  max-width: 340px;
  padding: 22px;
  background: #fffaf0;
  border-radius: 28px;
  box-shadow: 0 20px 50px rgba(90, 70, 40, 0.18);
}

.title {
  margin: 0 0 14px;
  text-align: center;
  font-size: 18px;
  font-weight: 600;
  color: #0f766e;
  letter-spacing: 1px;
}

.screen {
  padding: 14px 18px;
  margin-bottom: 18px;
  text-align: right;
  background: #0f766e;
  border-radius: 18px;
  color: #fff;
}

.small {
  min-height: 20px;
  font-size: 14px;
  opacity: 0.7;
}

.big {
  font-size: 40px;
  font-weight: 600;
  overflow-x: auto;
  white-space: nowrap;
}

.keys {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

.key {
  height: 60px;
  border: none;
  border-radius: 16px;
  font-size: 20px;
  font-weight: 500;
  cursor: pointer;
  background: #efe6d3;
  color: #3b3226;
  transition: transform 0.1s, filter 0.15s;
}

.key:hover {
  filter: brightness(0.95);
}

.key:active {
  transform: scale(0.94);
}

.key.fn {
  background: #fde2cf;
  color: #c2410c;
}

.key.op {
  background: #ccefe9;
  color: #0f766e;
  font-size: 24px;
}

.key.equals {
  background: #0f766e;
  color: #fff;
  font-size: 24px;
}

.key.wide {
  grid-column: span 2;
}

@media (max-width: 380px) {
  .calc {
    padding: 16px;
    border-radius: 22px;
  }
  .key {
    height: 54px;
  }
  .big {
    font-size: 34px;
  }
}
```
### MAIN.jsx
```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './App.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
)
```
### INDEX.html
```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Simple Calculator</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```
### PACKAGE.json
```json
{
  "name": "my-calculator",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.1",
    "vite": "^5.4.0"
  }
}
```
### VITE.CONFIG
```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

// base './' lets the built site work on GitHub Pages
export default defineConfig({
  plugins: [react()],
  base: './',
})
```


## OUTPUT

<img width="611" height="779" alt="image" src="https://github.com/user-attachments/assets/e20fad30-7392-408b-a327-14c13fcfe664" />

## RESULT
The program for developing a simple calculator in React.js is executed successfully.
