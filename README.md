<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width,initial-scale=1.0">
    <title>Telugu Unicode to Non-Unicode Converter</title>
    <style>
        body { font-family: Arial, sans-serif; padding: 2rem; background: #fafafa; }
        h1 { font-size: 1.8rem; font-weight: bold; text-align: center; margin-bottom: 1rem; }
        textarea { width: 100%; min-height: 120px; margin-bottom: 1rem; font-size: 1.1rem; padding: 0.5rem; }
        button { font-size: 1rem; padding: 0.7rem 1.3rem; cursor: pointer; }
        .container { max-width: 800px; margin: auto; }
    </style>
</head>
<body>

<div class="container">
    <!-- Developer credit -->
    <h1><b>Developer: Shiva</b></h1>

    <label><strong>Enter Telugu Unicode Text:</strong></label>
    <textarea id="unicodeInput" placeholder="Paste Unicode Telugu here..."></textarea>

    <button onclick="convertText()">Convert to Non-Unicode</button>

    <label><strong>Converted Non-Unicode Output:</strong></label>
    <textarea id="nonUnicodeOutput" readonly></textarea>
</div>

<script>
    // ===== 1. Mapping Table =====
    // This must be expanded to cover all Telugu Unicode → specific legacy codes.
    // Example values: replace the right side with actual legacy font glyphs.
    const unicodeToNonUnicodeMap = {
        "అ": "a", // example only — replace with actual legacy glyph
        "ఆ": "aa", // example only
        "ఇ": "i",
        "ఈ": "ii",
        "ఉ": "u",
        "ఊ": "uu",
        // Add all Telugu chars you need here
    };

    // ===== 2. Conversion Function =====
    function convertText() {
        const input = document.getElementById("unicodeInput").value;
        let result = "";

        for (let char of input) {
            // direct map or keep unchanged if not in mapping
            result += unicodeToNonUnicodeMap[char] ?? char;
        }

        document.getElementById("nonUnicodeOutput").value = result;
    }
</script>

</body>
</html>
