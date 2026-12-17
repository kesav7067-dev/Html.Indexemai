
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Email Spam Detection</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #141e30, #243b55);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

.container {
    background: white;
    width: 100%;
    max-width: 550px;
    padding: 35px;
    border-radius: 18px;
    box-shadow: 0 10px 35px rgba(0,0,0,0.3);
}

h1 {
    text-align: center;
    color: #243b55;
    font-size: 27px;
}

.subtitle {
    text-align: center;
    color: #777;
    margin-bottom: 30px;
}

label {
    font-weight: bold;
    color: #333;
}

textarea {
    width: 100%;
    height: 170px;
    margin-top: 12px;
    padding: 15px;
    border: 1px solid #ccc;
    border-radius: 10px;
    font-size: 15px;
    resize: vertical;
    outline: none;
}

textarea:focus {
    border-color: #526bce;
}

button {
    width: 100%;
    padding: 14px;
    margin-top: 20px;
    background: #526bce;
    color: white;
    border: none;
    border-radius: 9px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
}

button:hover {
    background: #354ba8;
}

button:disabled {
    opacity: 0.6;
    cursor: wait;
}

#result {
    margin-top: 22px;
    padding: 15px;
    border-radius: 10px;
    text-align: center;
    font-size: 18px;
    font-weight: bold;
    display: none;
}

.spam {
    background: #ffe5e5;
    color: #d62828;
}

.safe {
    background: #e0f8e9;
    color: #16834a;
}

.error {
    background: #fff0d9;
    color: #a65b00;
}

.footer {
    text-align: center;
    color: #888;
    font-size: 12px;
    margin-top: 25px;
}
</style>
</head>

<body>

<div class="container">

    <h1>📧 Email Spam Detection</h1>

    <p class="subtitle">
        Machine Learning Based Email Spam Detector
    </p>

    <label for="email">Enter Email Message</label>

    <textarea
        id="email"
        placeholder="Type or paste your email message here..."
    ></textarea>

    <button id="checkBtn" onclick="checkSpam()">
        Check Email
    </button>

    <div id="result"></div>

    <p class="footer">
        Powered by Python, Machine Learning & FastAPI
    </p>

</div>

<script>
const API_URL = "http://127.0.0.1:8000";

async function checkSpam() {

    const email = document.getElementById("email").value.trim();
    const result = document.getElementById("result");
    const button = document.getElementById("checkBtn");

    if (email === "") {
        showResult("Please enter an email message!", "error");
        return;
    }

    button.disabled = true;
    button.innerText = "Analyzing...";
    result.style.display = "none";

    try {

        const response = await fetch(API_URL + "/predict", {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                email: email
            })
        });

        const data = await response.json();

        if (!response.ok) {
            throw new Error(data.detail || "Prediction failed");
        }

        const prediction =
            data.prediction ?? data.result ?? data.label;

        if (prediction === undefined) {
            throw new Error("Prediction field not found in API response");
        }

        const value = String(prediction).toLowerCase();

        if (value.includes("spam") && !value.includes("not")) {
            showResult("⚠ SPAM EMAIL DETECTED!", "spam");
        }
        else {
            showResult("✓ NOT SPAM - SAFE EMAIL", "safe");
        }

    } catch (error) {

        showResult(
            "API Error: " + error.message +
            ". Please check your FastAPI server.",
            "error"
        );

    } finally {

        button.disabled = false;
        button.innerText = "Check Email";

    }
}

function showResult(message, type) {

    const result = document.getElementById("result");

    result.innerText = message;
    result.className = type;
    result.style.display = "block";
}
</script>

</body>
</html>
