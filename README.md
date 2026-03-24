# Calculadora-horas-extras
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora de Horas Extras e VR</title>
    <style>
       
        :root {
            --primary: #4f46e5;
            --primary-hover: #4338ca;
            --bg: #f8fafc;
            --text-main: #1e293b;
            --text-sub: #64748b;
            --card-bg: #ffffff;
        }

        body {
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            background-color: var(--bg);
            background-image: radial-gradient(at 0% 0%, rgba(79, 70, 229, 0.1) 0px, transparent 50%), 
                              radial-gradient(at 100% 0%, rgba(16, 185, 129, 0.1) 0px, transparent 50%);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }

        .card {
            background: var(--card-bg);
            padding: 2.5rem;
            border-radius: 24px;
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
            width: 100%;
            max-width: 480px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        h2 { 
            color: var(--text-main); 
            text-align: center; 
            margin-bottom: 30px; 
            font-weight: 800;
            letter-spacing: -0.025em;
            font-size: 1.75rem;
        }
        
        /* Seção de Configurações Melhores */
        .config-section {
            background: #f1f5f9;
            padding: 20px;
            border-radius: 16px;
            margin-bottom: 25px;
        }

        .config-section h3 { 
            margin-top: 0; 
            font-size: 0.75rem; 
            color: var(--text-sub); 
            text-transform: uppercase; 
            letter-spacing: 0.1em;
            margin-bottom: 15px;
        }

        .grid-config { 
            display: grid; 
            grid-template-columns: repeat(3, 1fr); 
            gap: 12px; 
        }
        
        label { 
            display: block; 
            margin-top: 15px; 
            font-weight: 600; 
            color: var(--text-main); 
            font-size: 0.9rem;
            margin-bottom: 6px;
        }

        input {
            width: 100%;
            padding: 12px 16px;
            border: 2px solid #e2e8f0;
            border-radius: 12px;
            box-sizing: border-box;
            font-size: 1rem;
            transition: all 0.2s;
            color: var(--text-main);
        }

        input:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 4px rgba(79, 70, 229, 0.1);
        }

        .input-destaque { 
            background: #fff;
        }

        button {
            width: 100%;
            padding: 16px;
            margin-top: 30px;
            background-color: var(--primary);
            color: white;
            border: none;
            border-radius: 14px;
            cursor: pointer;
            font-size: 1.1rem;
            font-weight: 700;
            transition: all 0.3s;
            box-shadow: 0 4px 6px -1px rgba(79, 70, 229, 0.2);
        }

        button:hover { 
            background-color: var(--primary-hover);
            transform: translateY(-2px);
            box-shadow: 0 10px 15px -3px rgba(79, 70, 229, 0.3);
        }

        button:active { transform: translateY(0); }

        /* Resumo estilizado */
        .resumo {
            margin-top: 30px;
            padding: 20px;
            border-radius: 16px;
            background: linear-gradient(145deg, #ffffff, #f1f5f9);
            border: 1px solid #e2e8f0;
        }

        .resumo p { 
            margin: 12px 0; 
            display: flex; 
            justify-content: space-between; 
            color: var(--text-sub);
            font-size: 0.95rem;
        }

        .resumo span {
            color: var(--text-main);
            font-weight: 700;
        }

        .total-geral-container { 
            margin-top: 15px;
            padding-top: 15px;
            border-top: 2px dashed #e2e8f0;
            font-size: 1.4rem !important;
        }

        .total-geral-container strong {
            color: var(--primary) !important;
        }

        .total-geral-container span {
            color: var(--primary) !important;
            font-size: 1.5rem;
        }

    </style>
</head>
<body>

    <div class="card">
        <h2>Minha Calculadora</h2>

        <h3>Vale Refeição</h3>
        <label>Dias com Hora Extra (R$ 17,12/dia):</label>
        <input type="number" id="diasVR" placeholder="Ex: 5 dias">

        <h3>Horas Extras</h3>
        <label>Horas 50% (R$ 16,76):</label>
        <input type="number" id="hora50" placeholder="Ex: 10" step="0.5">

        <label>Horas 80% (R$ 20,11):</label>
        <input type="number" id="hora80" placeholder="Ex: 5" step="0.5">

        <button onclick="calcularTudo()">Calcular Total</button>

        <div class="resumo">
            <p>Total Vale Refeição: <span id="totalVR" class="valor-resultado">R$ 0,00</span></p>
            <p>Total Horas Extras: <span id="totalHE" class="valor-resultado">R$ 0,00</span></p>
            <p>DSR (25% s/ HE): <span id="dsr" class="valor-resultado">R$ 0,00</span></p>
            <p class="total-geral-container"><strong>Total a Receber: <span id="totalGeral">R$ 0,00</span></strong></p>
        </div>
    </div>

    <script>
        function calcularTudo() {
            // Valores fixos (conforme o site original)
            const VALOR_VR_DIARIO = 17.12;
            const VALOR_HORA_50 = 16.76;
            const VALOR_HORA_80 = 20.11;

            // Pegando as entradas do usuário
            const diasVR = parseInt(document.getElementById('diasVR').value) || 0;
            const qtd50 = parseFloat(document.getElementById('hora50').value) || 0;
            const qtd80 = parseFloat(document.getElementById('hora80').value) || 0;

            // Cálculos
            const totalVR = diasVR * VALOR_VR_DIARIO;
            const totalHE = (qtd50 * VALOR_HORA_50) + (qtd80 * VALOR_HORA_80);
            const valorDSR = totalHE * 0.25;
            const totalGeral = totalVR + totalHE + valorDSR;

            // Formatação para Real (BRL)
            const formatar = (valor) => valor.toLocaleString('pt-br', { style: 'currency', currency: 'BRL' });

            // Exibindo no HTML
            document.getElementById('totalVR').innerText = formatar(totalVR);
            document.getElementById('totalHE').innerText = formatar(totalHE);
            document.getElementById('dsr').innerText = formatar(valorDSR);
            document.getElementById('totalGeral').innerText = formatar(totalGeral);
        }
    </script>

</body>
</html>
