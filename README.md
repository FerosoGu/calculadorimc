<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora IMC Interativa</title>
    <link rel="stylesheet" href="https://pyscript.net/releases/2024.1.1/core.css" />
    <script type="module" src="https://pyscript.net/releases/2024.1.1/core.js"></script>
    
    <style>
        body { font-family: sans-serif; display: flex; justify-content: center; padding: 50px; background-color: #f0f2f5; }
        .card { background: white; padding: 2rem; border-radius: 15px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); width: 350px; }
        input { width: 100%; padding: 10px; margin: 10px 0; border: 1px solid #ddd; border-radius: 5px; box-sizing: border-box; }
        button { width: 100%; padding: 10px; background-color: #28a745; color: white; border: none; border-radius: 5px; cursor: pointer; font-weight: bold; }
        button:hover { background-color: #218838; }
        #resultado { margin-top: 20px; padding: 15px; border-radius: 5px; display: none; }
    </style>
</head>
<body>

<div class="card">
    <h2>Calculadora de IMC</h2>
    
    <label>Nome:</label>
    <input type="text" id="nome" placeholder="Digite seu nome">
    
    <label>Peso (kg):</label>
    <input type="number" id="peso" step="0.1" placeholder="Ex: 84.5">
    
    <label>Altura (m):</label>
    <input type="number" id="altura" step="0.01" placeholder="Ex: 1.69">
    
    <button py-click="calcular_imc">Calcular Agora</button>

    <div id="resultado"></div>
</div>

<script type="py">
    from pyscript import document

    def calcular_imc(event):
        # Pegando os valores das caixinhas de input
        nome = document.querySelector("#nome").value
        peso_str = document.querySelector("#peso").value
        altura_str = document.querySelector("#altura").value
        div_res = document.querySelector("#resultado")

        # Validação simples
        if not nome or not peso_str or not altura_str:
            div_res.innerText = "Por favor, preencha todos os campos!"
            div_res.style.display = "block"
            div_res.style.backgroundColor = "#ffebee"
            return

        peso = float(peso_str)
        altura = float(altura_str)
        
        # Cálculo do IMC (Fórmula correta: peso / altura²)
        imc = peso / (altura ** 2)
        
        # Lógica de classificação
        if imc < 18.5:
            status = 'Abaixo do peso'
        elif 18.5 <= imc < 24.9:
            status = 'Peso normal'
        elif 25.0 <= imc < 29.9:
            status = 'Sobrepeso'
        elif 30.0 <= imc < 39.9:
            status = 'Obesidade'
        else:
            status = 'Obesidade grave'

        # Exibindo o resultado no HTML
        div_res.style.display = "block"
        div_res.style.backgroundColor = "#e8f5e9"
        div_res.innerHTML = f"""
            <strong>{nome}</strong>, seu IMC é <strong>{imc:.2f}</strong><br>
            Classificação: <strong>{status}</strong>
        """
</script>

</body>
</html>
