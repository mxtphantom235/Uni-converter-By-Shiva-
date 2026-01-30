<!DOCTYPE html>
<html lang="te">
<head>
<meta charset="UTF-8">
<title>Telugu Unicode to AnuScript Converter</title>

<style>
body{
    font-family: Arial, sans-serif;
    background:#f5f5f5;
    padding:20px;
}
.container{
    max-width:900px;
    margin:auto;
    background:#fff;
    padding:20px;
    border-radius:8px;
}
h1{
    text-align:center;
    font-weight:bold;
}
textarea{
    width:100%;
    height:140px;
    font-size:18px;
    padding:10px;
    margin:10px 0;
}
button{
    padding:10px 20px;
    font-size:16px;
    cursor:pointer;
}
.footer{
    text-align:center;
    margin-top:10px;
    font-weight:bold;
}
</style>
</head>

<body>
<div class="container">

<h1>Telugu Unicode → AnuScript Converter</h1>
<div class="footer">Developer: <b>Shiva</b></div>

<label>Unicode Telugu Text</label>
<textarea id="unicode"></textarea>

<button onclick="convert()">Convert</button>

<label>AnuScript / Non-Unicode Output</label>
<textarea id="legacy"></textarea>

</div>

<script>
// =====================
// BASIC UNICODE → ANUSCRIPT MAP
// =====================
const map = {
"అ":"A","ఆ":"B","ఇ":"C","ఈ":"D","ఉ":"E","ఊ":"F",
"ఎ":"G","ఏ":"H","ఐ":"I","ఒ":"J","ఓ":"K","ఔ":"L",

"క":"M","ఖ":"N","గ":"O","ఘ":"P","ఙ":"Q",
"చ":"R","ఛ":"S","జ":"T","ఝ":"U","ఞ":"V",
"ట":"W","ఠ":"X","డ":"Y","ఢ":"Z","ణ":"a",
"త":"b","థ":"c","ద":"d","ధ":"e","న":"f",
"ప":"g","ఫ":"h","బ":"i","భ":"j","మ":"k",
"య":"l","ర":"m","ల":"n","వ":"o",
"శ":"p","ష":"q","స":"r","హ":"s","ళ":"t",

"ా":"A","ి":"i","ీ":"I","ు":"u","ూ":"U",
"ృ":"R","ె":"e","ే":"E","ై":"Y",
"ొ":"o","ో":"O","ౌ":"W",

"్":"्",

"ం":"M","ః":"H","ँ":"~"
};

// =====================
// CONVERSION FUNCTION
// =====================
function convert(){
    let text = document.getElementById("unicode").value;

    // Step 1: Handle 'ి' (pre-base vowel) reposition
    text = text.replace(/([క-హ])ి/g, "i$1");

    // Step 2: Replace characters using map
    let out = "";
    for(let ch of text){
        out += map[ch] !== undefined ? map[ch] : ch;
    }

    document.getElementById("legacy").value = out;
}
</script>

</body>
</html>
