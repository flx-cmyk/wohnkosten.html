<!DOCTYPE html>
<html lang="de">

<head>

<meta charset="UTF-8">

<meta name="viewport"
content="width=device-width, initial-scale=1.0">

<title>Wohnkosten-Rechner – WohnCheck</title>

<style>

body {
    font-family: Arial, sans-serif;
    background: #f5f7fa;
    margin: 0;
    padding: 20px;
}

.calculator {

    max-width: 520px;

    margin: auto;

    background: white;

    padding: 30px;

    border-radius: 18px;

    box-shadow:
    0 8px 30px
    rgba(0,0,0,0.08);

}

h1 {

    margin-top: 0;

    color: #1f2937;

}

.intro {

    color: #6b7280;

    line-height: 1.5;

}

label {

    display: block;

    margin-top: 18px;

    margin-bottom: 6px;

    font-weight: bold;

    color: #374151;

}

input {

    width: 100%;

    padding: 12px;

    border:
    1px solid #d1d5db;

    border-radius: 8px;

    font-size: 16px;

    box-sizing: border-box;

}

button {

    width: 100%;

    margin-top: 25px;

    padding: 14px;

    border: none;

    border-radius: 10px;

    background: #2563eb;

    color: white;

    font-size: 16px;

    font-weight: bold;

    cursor: pointer;

}

button:hover {

    background: #1d4ed8;

}

.result {

    margin-top: 25px;

    padding: 20px;

    background: #eff6ff;

    border-radius: 12px;

    text-align: center;

    color: #1e40af;

}

.monthly {

    font-size: 28px;

    font-weight: bold;

    margin-top: 8px;

}

.yearly {

    font-size: 20px;

    font-weight: bold;

    margin-top: 8px;

}

.note {

    margin-top: 20px;

    font-size: 12px;

    color: #6b7280;

}

</style>

</head>

<body>

<div class="calculator">

<h1>
💶 Wohnkosten-Rechner
</h1>

<p class="intro">

Was kostet deine Wohnung tatsächlich pro Monat?

Berücksichtige neben der Miete auch Nebenkosten,
Strom, Internet und weitere Ausgaben.

</p>


<label>
Kaltmiete
</label>

<input
type="number"
id="rent"
value="900"
min="0"
>


<label>
Nebenkosten
</label>

<input
type="number"
id="additional"
value="250"
min="0"
>


<label>
Strom
</label>

<input
type="number"
id="electricity"
value="70"
min="0"
>


<label>
Internet
</label>

<input
type="number"
id="internet"
value="40"
min="0"
>


<label>
Stellplatz / Garage
</label>

<input
type="number"
id="parking"
value="0"
min="0"
>


<label>
Sonstige monatliche Kosten
</label>

<input
type="number"
id="other"
value="0"
min="0"
>


<button onclick="calculate()">

KOSTEN BERECHNEN

</button>


<div
id="result"
class="result"
>

Dein Ergebnis erscheint hier.

</div>


<p class="note">

Hinweis: Die Berechnung dient als persönliche
Orientierung. Tatsächliche Kosten können abweichen.

</p>

</div>


<script>

function calculate() {

    const rent =
    Number(
        document.getElementById("rent").value
    );

    const additional =
    Number(
        document.getElementById("additional").value
    );

    const electricity =
    Number(
        document.getElementById("electricity").value
    );

    const internet =
    Number(
        document.getElementById("internet").value
    );

    const parking =
    Number(
        document.getElementById("parking").value
    );

    const other =
    Number(
        document.getElementById("other").value
    );


    const monthly =
    rent +
    additional +
    electricity +
    internet +
    parking +
    other;


    const yearly =
    monthly * 12;


    document.getElementById("result").innerHTML =

    "Monatliche Wohnkosten" +

    "<div class='monthly'>" +

    monthly.toLocaleString(
        "de-DE",
        {
            style: "currency",
            currency: "EUR"
        }
    ) +

    "</div>" +

    "<br>" +

    "Jährliche Wohnkosten" +

    "<div class='yearly'>" +

    yearly.toLocaleString(
        "de-DE",
        {
            style: "currency",
            currency: "EUR"
        }
    ) +

    "</div>";

}

</script>

</body>

</html>
