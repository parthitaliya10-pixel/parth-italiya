<!DOCTYPE html>
<html lang="gu">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ઇટાલિયા પરિવાર</title>

<style>
body {
    font-family: 'Noto Sans Gujarati', sans-serif;
    margin: 0;
    background: #f5f5f5;
}

.header {
    background: black;
    color: white;
    text-align: center;
    padding: 25px;
}

.container {
    max-width: 500px;
    margin: 20px auto;
    background: white;
    padding: 20px;
    border-radius: 12px;
}

input, select {
    width: 100%;
    padding: 12px;
    margin: 8px 0 16px;
    border-radius: 8px;
    border: 1px solid #ccc;
}

button {
    width: 100%;
    padding: 14px;
    background: black;
    color: white;
    border: none;
    border-radius: 10px;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background: #333;
}
</style>

</head>
<body>

<div class="header">
    <h1>ઇટાલિયા પરિવાર</h1>
    <p>દ્વિતીય સ્નેહમિલન સમારોહ</p>
    <p>08/06/2025 રવિવાર</p>
</div>

<div class="container">
<form id="myForm">

<label>વ્યક્તિનું નામ *</label>
<input type="text" name="name" required>

<label>પિતાનું નામ *</label>
<input type="text" name="father" required>

<label>સભ્યો સંખ્યા *</label>
<select name="members" required>
<option value="">પસંદ કરો</option>
<option>1</option><option>2</option><option>3</option>
<option>4</option><option>5</option><option>6</option>
<option>7</option><option>8</option><option>9</option>
<option>10</option>
<option>11 (બાળક)</option>
<option>11 (યુવાન)</option>
<option>11 (વડીલ)</option>
<option>12 (બાળક)</option>
<option>12 (યુવાન)</option>
<option>12 (વડીલ)</option>
</select>

<label>ગામ / શહેર *</label>
<input type="text" name="city" required>

<button type="submit">સબમિટ કરો</button>

</form>

<p id="msg" style="text-align:center;color:green;"></p>

</div>

<script>
const scriptURL = "PASTE_YOUR_GOOGLE_SCRIPT_URL_HERE";

document.getElementById("myForm").addEventListener("submit", function(e){
    e.preventDefault();

    const formData = new FormData(this);

    fetch(scriptURL, { method: "POST", body: formData })
    .then(response => {
        document.getElementById("msg").innerText = "સફળતાપૂર્વક સબમિટ થયું!";
        this.reset();
    })
    .catch(error => {
        document.getElementById("msg").innerText = "Error! ફરી પ્રયાસ કરો.";
    });
});
</script>

</body>
</html>
