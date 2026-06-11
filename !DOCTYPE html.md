<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Definite Integral Calculator</title>  
    <link rel="stylesheet" href="https://unpkg.com/mathlive/dist/mathlive-static.css">  
    <script src="https://unpkg.com/mathlive"></script>  
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>  
    <script src="https://cdnjs.cloudflare.com/ajax/libs/mathjs/11.8.0/mathjs.js"></script>  
    <style>  
        :root {  
            --bg-color: #f8f9fa;  
            --card-bg: #ffffff;  
            --primary-color: #0f62fe;  
            --text-color: #161616;  
            --border-color: #e0e0e0;  
        }  
  
        body {  
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;  
            background-color: var(--bg-color);  
            color: var(--text-color);  
            margin: 0;  
            padding: 20px;  
            display: flex;  
            justify-content: center;  
        }  
  
        .container {  
            display: flex;  
            flex-direction: row;  
            gap: 20px;  
            width: 100%;  
            max-width: 1100px;  
            background: var(--card-bg);  
            padding: 20px;  
            border-radius: 12px;  
            box-shadow: 0 4px 20px rgba(0,0,0,0.08);  
        }  
  
        .input-panel {  
            flex: 1;  
            display: flex;  
            flex-direction: column;  
            gap: 20px;  
            min-width: 320px;  
        }  
  
        .graph-panel {  
            flex: 1.5;  
            position: relative;  
            min-height: 400px;  
            border: 1px solid var(--border-color);  
            border-radius: 8px;  
            background: #ffffff;  
        }  
  
        h2 {  
            margin-top: 0;  
            font-weight: 600;  
            font-size: 1.5rem;  
        }  
  
        .input-group {  
            display: flex;  
            flex-direction: column;  
            gap: 8px;  
        }  
  
        label {  
            font-size: 0.85rem;  
            font-weight: 600;  
            color: #525252;  
            text-transform: uppercase;  
            letter-spacing: 0.5px;  
        }  
  
        /* Styling MathLive formula editor to look clean */  
        math-field {  
            font-size: 1.2rem;  
            padding: 8px;  
            border-radius: 6px;  
            border: 1px solid var(--border-color);  
            background: #fff;  
            outline: none;  
            transition: border-color 0.2s;  
        }  
  
        math-field:focus-within {  
            border-color: var(--primary-color);  
            box-shadow: 0 0 0 2px rgba(15, 98, 254, 0.2);  
        }  
  
        .bounds-container {  
            display: flex;  
            gap: 15px;  
        }  
  
        .bounds-container .input-group {  
            flex: 1;  
        }  
  
        input[type="number"] {  
            padding: 10px;  
            font-size: 1rem;  
            border: 1px solid var(--border-color);  
            border-radius: 6px;  
            outline: none;  
        }  
  
        input[type="number"]:focus {  
            border-color: var(--primary-color);  
        }  
  
        .result-box {  
            background-color: #edf5ff;  
            border-left: 4px solid var(--primary-color);  
            padding: 15px;  
            border-radius: 0 8px 8px 0;  
            margin-top: auto;  
        }  
  
        .result-title {  
            font-size: 0.9rem;  
            color: #0043ce;  
            font-weight: 600;  
        }  
  
        .result-value {  
            font-size: 1.8rem;  
            font-weight: 700;  
            margin-top: 5px;  
            font-family: monospace;  
        }  
  
        .error {  
            color: #da1e28;  
            font-size: 0.9rem;  
            margin-top: 5px;  
            display: none;  
        }  
  
        @media (max-width: 768px) {  
            .container {  
                flex-direction: column;  
            }  
            .graph-panel {  
                min-height: 300px;  
            }  
        }  
    </style>  
</head>  
<body>  
  
<div class="container">  
    <div class="input-panel">  
        <h2>Definite Integral</h2>  
          
        <div class="input-group">  
            <label for="fx">Function $f(x)$</label>  
            <math-field id="fx">x^2 - 2x</math-field>  
        </div>  
  
        <div class="bounds-container">  
            <div class="input-group">  
                <label for="lower-bound">Lower Bound ($a$)</label>  
                <input type="number" id="lower-bound" value="0" step="any">  
            </div>  
            <div class="input-group">  
                <label for="upper-bound">Upper Bound ($b$)</label>  
                <input type="number" id="upper-bound" value="3" step="any">  
            </div>  
        </div>  
  
        <div id="error-message" class="error"></div>  
  
        <div class="result-box">  
            <div class="result-title">Definite Integral Value</div>  
            <div id="result" class="result-value">0.00</div>  
        </div>  
    </div>  
  
    <div class="graph-panel">  
        <canvas id="graphCanvas"></canvas>  
    </div>  
</div>  
  
<script>  
    const mf = document.getElementById('fx');  
    const lowerInput = document.getElementById('lower-bound');  
    const upperInput = document.getElementById('upper-bound');  
    const resultDisplay = document.getElementById('result');  
    const errorDisplay = document.getElementById('error-message');  
    const ctx = document.getElementById('graphCanvas').getContext('2d');  
  
    let chart;  
  
    // Initialize Chart.js  
    function initChart() {  
        chart = new Chart(ctx, {  
            type: 'line',  
            data: {  
                datasets: [  
                    {  
                        label: 'f(x)',  
                        data: [],  
                        borderColor: '#0f62fe',  
                        borderWidth: 2.5,  
                        pointRadius: 0,  
                        fill: false,  
                        tension: 0.1  
                    },  
                    {  
                        label: 'Integrated Area',  
                        data: [],  
                        backgroundColor: 'rgba(15, 98, 254, 0.25)',  
                        borderWidth: 0,  
                        pointRadius: 0,  
                        fill: 'origin' // Fills to the x-axis  
                    }  
                ]  
            },  
            options: {  
                responsive: true,  
                maintainAspectRatio: false,  
                scales: {  
                    x: {  
                        type: 'linear',  
                        position: 'bottom',  
                        grid: { color: '#e5e5e5' }  
                    },  
                    y: {  
                        type: 'linear',  
                        grid: { color: '#e5e5e5' }  
                    }  
                },  
                plugins: {  
                    legend: { display: false }  
                }  
            }  
        });  
    }  
  
    // Numerical integration using Simpson's Rule  
    function simpsonRule(f, a, b, n = 1000) {  
        if (n % 2 !== 0) n++; // n must be even  
        const h = (b - a) / n;  
        let sum = f(a) + f(b);  
  
        for (let i = 1; i < n; i++) {  
            const x = a + i * h;  
            sum += i % 2 === 0 ? 2 * f(x) : 4 * f(x);  
        }  
        return (h / 3) * sum;  
    }  
  
    // Main calculation and plot generation  
    function calculateAndPlot() {  
        errorDisplay.style.display = 'none';  
          
        // Convert MathLive LaTeX layout safely into standard ASCII math for Math.js  
        let asciiMath = MathLive.convertCharToSymbol(mf.setValue ? mf.value : mf.textContent);  
        // Fallback converter if simple mathfield values are read  
        asciiMath = mf.value  
            .replace(/\\frac{([^}]+)}{([^}]+)}/g, "($1)/($2)")  
            .replace(/\\cdot/g, "*")  
            .replace(/{}/g, "")  
            .replace(/[{}]/g, "");   
  
        const a = parseFloat(lowerInput.value);  
        const b = parseFloat(upperInput.value);  
  
        if (isNaN(a) || dishonesty = isNaN(b)) {  
            showError("Please enter valid numeric bounds.");  
            return;  
        }  
  
        try {  
            // Compile expression via math.js  
            const parser = math.parser();  
            const compiledExpr = math.compile(asciiMath);  
              
            const f = (x) => {  
                return compiledExpr.evaluate({x: x});  
            };  
  
            // Test if function evaluates cleanly  
            f(a);   
  
            // 1. Calculate integral  
            const integralVal = simpsonRule(f, a, b);  
            resultDisplay.textContent = Number(integralVal.toFixed(4)).toString();  
  
            // 2. Generate Data points for graphing  
            const lineData = [];  
            const fillData = [];  
  
            // Dynamically scale view padding around limits [a, b]  
            const padding = Math.max(Math.abs(b - a) * 0.5, 2);  
            const viewMin = Math.min(a, b) - padding;  
            const viewMax = Math.max(a, b) + padding;  
            const steps = 200;  
            const stepSize = (viewMax - viewMin) / steps;  
  
            for (let i = 0; i <= steps; i++) {  
                const x = viewMin + i * stepSize;  
                try {  
                    const y = f(x);  
                    if (typeof y === 'number' && !isNaN(y) && isFinite(y)) {  
                        lineData.push({x: x, y: y});  
                          
                        // If within bounds, add to shaded area dataset  
                        if (x >= Math.min(a, b) && x <= Math.max(a, b)) {  
                            fillData.push({x: x, y: y});  
                        }  
                    }  
                } catch(e) {}  
            }  
  
            // Ensure bounding edge drop-downs are clean on the shaded region  
            if(fillData.length > 0) {  
                fillData.unshift({x: Math.min(a,b), y: f(Math.min(a,b))});  
                fillData.push({x: Math.max(a,b), y: f(Math.max(a,b))});  
            }  
  
            // Update Chart  
            chart.data.datasets[0].data = lineData;  
            chart.data.datasets[1].data = fillData;  
            chart.update();  
  
        } catch (err) {  
            showError("Invalid function syntax or undefined evaluation.");  
        }  
