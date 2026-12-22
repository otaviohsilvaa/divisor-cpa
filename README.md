<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Divisor Aleatório (Múltiplos)</title>
  <style>
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      background: #f3f4f6;
      color: #1f2937;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 16px;
    }
    .card {
      background: #ffffff;
      padding: 24px;
      border-radius: 16px;
      box-shadow: 0 4px 20px rgba(0,0,0,0.08);
      width: 100%;
      max-width: 420px;
    }
    h1 { font-size: 1.35rem; margin: 0 0 18px; text-align: center; color: #111827; }
    .grupo { margin-bottom: 14px; }
    label { display: block; font-size: 0.9rem; font-weight: 600; margin-bottom: 6px; color: #374151; }
    input {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid #d1d5db;
      border-radius: 8px;
      font-size: 1rem;
    }
    input:focus { outline: none; border-color: #2563eb; }
    .botoes { display: flex; gap: 10px; margin-top: 18px; }
    button {
      flex: 1;
      padding: 12px;
      border: none;
      border-radius: 8px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
    }
    .btn-gerar { background: #2563eb; color: #fff; }
    .btn-gerar:hover { background: #1d4ed8; }
    .btn-copiar { background: #e5e7eb; color: #1f2937; }
    .btn-copiar:hover { background: #d1d5db; }
    .erro {
      color: #dc2626;
      background: #fef2f2;
      padding: 10px;
      border-radius: 8px;
      font-size: 0.88rem;
      margin-top: 14px;
      display: none;
    }
    .resultado { margin-top: 20px; display: none; }
    .lista {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 10px;
    }
    .item {
      background: #eff6ff;
      color: #1e40af;
      border: 1px solid #bfdbfe;
      padding: 8px 14px;
      border-radius: 8px;
      font-weight: 700;
      font-size: 1.05rem;
    }
    .soma { margin-top: 12px; font-size: 0.88rem; color: #4b5563; text-align: right; }
  </style>
</head>
<body>
  <div class="card">
    <h1>Divisor de Valores Aleatórios</h1>

    <div class="grupo">
      <label for="total">Valor Total</label>
      <input type="number" id="total" value="200" min="1">
    </div>

    <div class="grupo">
      <label for="partes">Quantidade de Partes</label>
      <input type="number" id="partes" value="5" min="2">
    </div>

    <div class="grupo">
      <label for="multiplo">Múltiplo de</label>
      <input type="number" id="multiplo" value="5" min="1">
    </div>

    <div class="botoes">
      <button class="btn-gerar" onclick="dividir()">Sortear Valores</button>
      <button class="btn-copiar" id="btnCopiar" onclick="copiar()" style="display:none;">Copiar</button>
    </div>

    <div class="erro" id="erro"></div>

    <div class="resultado" id="resultado">
      <label>Valores sorteados:</label>
      <div class="lista" id="lista"></div>
      <div class="soma" id="soma"></div>
    </div>
  </div>

  <script>
    let valoresAtuais = [];

    function dividir() {
      const total = parseInt(document.getElementById('total').value, 10);
      const partes = parseInt(document.getElementById('partes').value, 10);
      const multiplo = parseInt(document.getElementById('multiplo').value, 10);

      const erroEl = document.getElementById('erro');
      const resEl = document.getElementById('resultado');
      const btnCopiar = document.getElementById('btnCopiar');

      erroEl.style.display = 'none';
      resEl.style.display = 'none';
      btnCopiar.style.display = 'none';

      if (isNaN(total) || isNaN(partes) || isNaN(multiplo) || total <= 0 || partes < 2 || multiplo <= 0) {
        mostrarErro('Preencha todos os campos com valores válidos.');
        return;
      }

      if (total % multiplo !== 0) {
        mostrarErro(`O valor total (${total}) precisa ser divisível por ${multiplo}.`);
        return;
      }

      const unidades = total / multiplo;
      if (unidades < partes) {
        mostrarErro(`O valor é muito baixo para dividir em ${partes} partes múltiplas de ${multiplo}.`);
        return;
      }

      // Gera pontos de corte aleatórios sem repetição
      const cortes = new Set();
      while (cortes.size < partes - 1) {
        cortes.add(Math.floor(Math.random() * (unidades - 1)) + 1);
      }

      const pontos = [0, ...Array.from(cortes).sort((a, b) => a - b), unidades];
      valoresAtuais = [];

      for (let i = 0; i < partes; i++) {
        valoresAtuais.push((pontos[i + 1] - pontos[i]) * multiplo);
      }

      const listaEl = document.getElementById('lista');
      listaEl.innerHTML = '';
      valoresAtuais.forEach(val => {
        const div = document.createElement('div');
        div.className = 'item';
        div.textContent = val;
        listaEl.appendChild(div);
      });

      document.getElementById('soma').textContent = `Soma conferida: ${valoresAtuais.reduce((a, b) => a + b, 0)}`;
      resEl.style.display = 'block';
      btnCopiar.style.display = 'block';
    }

    function mostrarErro(msg) {
      const erroEl = document.getElementById('erro');
      erroEl.textContent = msg;
      erroEl.style.display = 'block';
    }

    function copiar() {
      if (!valoresAtuais.length) return;
      navigator.clipboard.writeText(valoresAtuais.join(', '));
      const btn = document.getElementById('btnCopiar');
      btn.textContent = 'Copiado!';
      setTimeout(() => btn.textContent = 'Copiar', 1500);
    }

    dividir();
  </script>
</body>
</html>
