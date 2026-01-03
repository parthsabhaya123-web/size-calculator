[index.html](https://github.com/user-attachments/files/24415096/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>Trishla Calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="calculator-card">
        <h1>Trishla Size Calculator</h1>
        
        <div class="input-group">
            <input type="number" id="inputValue" placeholder="Enter value" oninput="convert()">
            <select id="inputUnit" onchange="convert()">
                <option value="inch">Inch</option>
                <option value="mm">MM</option>
                <option value="aani">Aani</option>
                <option value="doro">Doro</option>
            </select>
        </div>

        <div class="results">
            <div class="result-item"><strong>Inch:</strong> <span id="res-inch">0</span></div>
            <div class="result-item"><strong>MM:</strong> <span id="res-mm">0</span></div>
            <div class="result-item"><strong>Aani:</strong> <span id="res-aani">0</span></div>
            <div class="result-item"><strong>Doro:</strong> <span id="res-doro">0</span></div>
        </[Uploading script.js…]()
div>function convert() {
    const val = parseFloat(document.getElementById('inputValue').value);
    const unit = document.getElementById('inputUnit').value;

    if (isNaN(val)) return;

    // Conversion factors relative to 1 Inch
    const MM_PER_INCH = 25.4;
    const AANI_PER_INCH = 16.0;
    const DORO_PER_INCH = 8.0;

    let inchVal;

    // 1. Convert everything to Inch first
    if (unit === "inch") inchVal = val;
    else if (unit === "mm") inchVal = val / MM_PER_INCH;
    else if (unit === "aani") inchVal = val / AANI_PER_INCH;
    else if (unit === "doro") inchVal = val / DORO_PER_INCH;

    // 2. Calculate and display all units
    document.getElementById('res-inch').innerText = inchVal.toFixed(4);
    document.getElementById('res-mm').innerText = (inchVal * MM_PER_INCH).toFixed(4);
    document.getElementById('res-aani').innerText = (inchVal * AANI_PER_INCH).toFixed(4);
    document.getElementById('res-doro').innerText = (inchVal * DORO_PER_INCH).toFixed(4);
}
    </div>

    <script src="script.js"></script>
</body>
</html>
[style.css](https://github.com/user-attachments/files/24415112/style.css)
body {
    font-family: Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background-color: #f0f2f5;
    margin: 0;
}

.calculator-card {
    background: white;
    padding: 2rem;
    border-radius: 12px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    width: 350px;
    text-align: center;
}

.input-group {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
}

input, select {
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 5px;
    width: 100%;
}

.results {
    text-align: left;
    background: #f9f9f9;
    padding: 15px;
    border-radius: 8px;
}

.result-item {
    margin-bottom: 10px;
    font-size: 1.1rem;
}
