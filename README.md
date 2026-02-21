<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TokShop Safe Roteiro</title>
<style>
body {
    font-family: Arial, sans-serif;
    background: #0f0f0f;
    color: white;
    padding: 20px;
}
input, select, button, textarea {
    width: 100%;
    padding: 10px;
    margin-top: 10px;
    border-radius: 8px;
    border: none;
}
button {
    background: #00ff88;
    font-weight: bold;
    cursor: pointer;
}
.result {
    margin-top: 20px;
    background: #1c1c1c;
    padding: 15px;
    border-radius: 10px;
}
.alert {
    color: red;
    font-weight: bold;
}
</style>
</head>
<body>

<h2>TokShop Safe - Gerador de Roteiro</h2>

<label>Nome do Produto</label>
<input type="text" id="produto">

<label>Categoria</label>
<select id="categoria">
<option>Suplemento</option>
<option>Beleza</option>
<option>Casa</option>
<option>Outro</option>
</select>

<label>Público</label>
<input type="text" id="publico">

<button onclick="gerarRoteiro()">Gerar roteiro seguro</button>

<div class="result" id="resultado"></div>

<script>

function gerarRoteiro() {
    let produto = document.getElementById("produto").value;
    let publico = document.getElementById("publico").value;

    let roteiro = `
🎬 Hook:
"Tenho tentado organizar melhor minha rotina ultimamente..."

📦 Desenvolvimento:
"Incluí o ${produto} como parte dos meus hábitos diários. Muita gente do público ${publico} tem usado como parte da rotina."

🛒 CTA:
"Se fizer sentido pra você, dá uma olhada aqui no TikTok Shop."
`;

    let palavrasProibidas = ["cura","elimina","dor","ansiedade","insônia","garantido","resultado","trata"];
    let alerta = "";

    palavrasProibidas.forEach(p => {
        if (roteiro.toLowerCase().includes(p)) {
            alerta = "⚠️ Atenção: Pode conter palavra sensível.";
        }
    });

    document.getElementById("resultado").innerHTML = roteiro + "<br><br><span class='alert'>" + alerta + "</span>";
}

</script>

</body>
</html>
