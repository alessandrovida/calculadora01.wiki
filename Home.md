Welcome to the calculadora01 wiki!
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8"/>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <title>Calculadora de Custos</title>
  <style>
    :root {
      --bg: #f7f7f7;
      --card: #fff;
      --accent: #007bff;
      --muted: #666;
    }
    body {
      font-family: Arial, Helvetica, sans-serif;
      background: var(--bg);
      margin: 0;
      padding: 20px;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }
    .card {
      width: 100%;
      max-width: 600px;
      background: var(--card);
      border-radius: 12px;
      padding: 20px;
      box-shadow: 0 6px 24px rgba(0, 0, 0, 0.08);
    }
    h1 {
      margin: 0 0 8px;
      font-size: 24px;
      color: var(--accent);
    }
    p {
      margin: 0 0 16px;
      color: var(--muted);
    }
    .grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }
    label {
      font-size: 14px;
      color: #333;
      margin-bottom: 6px;
    }
    input[type="number"] {
      width: 100%;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid #ddd;
      font-size: 14px;
    }
    button {
      width: 100%;
      padding: 12px;
      border-radius: 8px;
      border: none;
      background: var(--accent);
      color: #fff;
      font-weight: 600;
      cursor: pointer;
      margin-top: 16px;
    }
    .result {
      margin-top: 20px;
      padding: 14px;
      border-radius: 10px;
      background: #f1f8ff;
      border: 1px solid #d7ecff;
      display: none;
    }
    footer {
      margin-top: 20px;
      font-size: 12px;
      color: var(--muted);
      text-align: center;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>Calculadora de Custos</h1>
    <p>Saiba exatamente quanto investir e quanto você ganhará por produto — resultado com impostos, taxas e margem.</p>
    
    <div class="grid">
      <div>
        <label>Custo do produto (unidade) — R$</label>
        <input id="custo_unit" type="number" step="0.01" value="50">
      </div>
      <div>
        <label>Volume estimado (unidades)</label>
        <input id="volume" type="number" step="1" value="100">
      </div>
      <div>
        <label>Frete por unidade — R$</label>
        <input id="frete_unit" type="number" step="0.01" value="5">
      </div>
      <div>
        <label>Embalagem por unidade — R$</label>
        <input id="embalagem_unit" type="number" step="0.01" value="2">
      </div>
      <div>
        <label>Taxas / Impostos (%) aplicados ao custo</label>
        <input id="impostos_pct" type="number" step="0.01" value="10">
      </div>
      <div>
        <label>Taxa da plataforma (%) sobre preço de venda</label>
        <input id="taxa_plataforma_pct" type="number" step="0.01" value="10">
      </div>
      <div>
        <label>Taxa de gateway (%) sobre preço de venda</label>
        <input id="taxa_gateway_pct" type="number" step="0.01" value="3.5">
      </div>
      <div>
        <label>Custo fixo total (ex: design, fotos) — R$</label>
        <input id="custo_fixo_total" type="number" step="0.01" value="200">
      </div>
      <div class="full">
        <label>Margem de lucro desejada (%) — sobre custo após impostos</label>
        <input id="margem_pct" type="number" step="0.01" value="40">
      </div>
    </div>
    
    <button id="calcBtn">Calcular</button>
    
    <div class="result" id="result">
      <strong>Resumo por unidade</strong>
      <div id="breakdown" style="margin-top:8px;"></div>
      <hr style="margin:12px 0">
      <strong>Resumo total (volume)</strong>
      <div id="summary" style="margin-top:8px;"></div>
      <hr style="margin:12px 0">
      <div class="small">Observações: impostos aplicados aqui são considerados sobre o custo; taxas de plataforma e gateway são aplicadas sobre o preço de venda e reduzem o lucro líquido.</div>
    </div>

    <footer>App simples gerado por Calculadora — entregue como bônus</footer>
  </div>

  <script>
    function fmt(v){ return Number(v).toLocaleString('pt-BR',{minimumFractionDigits:2,maximumFractionDigits:2}); }

    function calcular(){
      // Inputs
      const custo_unit = parseFloat(document.getElementById('custo_unit').value) || 0;
      const frete_unit = parseFloat(document.getElementById('frete_unit').value) || 0;
      const embalagem_unit = parseFloat(document.getElementById('embalagem_unit').value) || 0;
      const impostos_pct = parseFloat(document.getElementById('impostos_pct').value) || 0;
      const taxa_plataforma_pct = parseFloat(document.getElementById('taxa_plataforma_pct').value) || 0;
      const taxa_gateway_pct = parseFloat(document.getElementById('taxa_gateway_pct').value) || 0;
      const custo_fixo_total = parseFloat(document.getElementById('custo_fixo_total').value) || 0;
      const margem_pct = parseFloat(document.getElementById('margem_pct').value) || 0;
      const volume = parseInt(document.getElementById('volume').value) || 1;

      // base cost per unit (including share of fixed cost)
      const custo_fixo_por_unidade = custo_fixo_total / Math.max(volume,1);
      const base_cost = custo_unit + frete_unit + embalagem_unit + custo_fixo_por_unidade;

      // impostos aplicados sobre custo
      const impostos_valor = base_cost * (impostos_pct/100);
      const custo_após_impostos = base_cost + impostos_valor;

      // margem desejada (valor)
      const margem_valor = custo_após_impostos * (margem_pct/100);

      // preço antes das taxas de plataforma/gateway (o que você quer receber)
      const preco_antes_taxas = custo_após_impostos + margem_valor;

      // taxas sobre preço de venda
      const total_taxas_pct = (taxa_plataforma_pct + taxa_gateway_pct)/100;
      const taxas_valor = preco_antes_taxas * total_taxas_pct;

      // preço final cobrado ao cliente (inclui taxas)
      const preco_final = preco_antes_taxas + taxas_valor;

      // lucros
      const lucro_bruto_por_unidade = margem_valor; // antes das taxas sobre venda
      const lucro_liquido_por_unidade = margem_valor - taxas_valor; // depois das taxas cobradas sobre venda
      const investimento_total = base_cost * volume;
      const receita_total = preco_final * volume;
      const lucro_total = lucro_liquido_por_unidade * volume;
      const retorno_percent = (investimento_total > 0) ? (lucro_total / investimento_total) * 100 : 0;

      // render breakdown
      const bd = document.getElementById('breakdown');
      bd.innerHTML = `
        <div>Custo base por unidade: R$ <strong>${fmt(base_cost)}</strong></div>
        <div>Impostos sobre custo: R$ <strong>${fmt(impostos_valor)}</strong> (${impostos_pct.toFixed(2)}%)</div>
        <div>Custo após impostos: R$ <strong>${fmt(custo_após_impostos)}</strong></div>
        <div>Margem desejada: R$ <strong>${fmt(margem_valor)}</strong> (${margem_pct.toFixed(2)}%)</div>
        <div>Preço antes das taxas: R$ <strong>${fmt(preco_antes_taxas)}</strong></div>
        <div>Taxas (plataforma+gateway): R$ <strong>${fmt(taxas_valor)}</strong> (${(taxa_plataforma_pct+taxa_gateway_pct).toFixed(2)}%)</div>
        <div style="margin-top:6px"><strong>Preço final ao cliente: R$ ${fmt(preco_final)}</strong></div>
        <div style="margin-top:6px"><strong>Lucro bruto/unidade: R$ ${fmt(lucro_bruto_por_unidade)}</strong></div>
        <div><strong>Lucro líquido/unidade (após taxas): R$ ${fmt(lucro_liquido_por_unidade)}</strong></div>
      `;

      const sm = document.getElementById('summary');
      sm.innerHTML = `
        <div>Investimento total (custo base × volume): R$ <strong>${fmt(investimento_total)}</strong></div>
        <div>Receita total (preço final × volume): R$ <strong>${fmt(receita_total)}</strong></div>
        <div>Lucro líquido total: R$ <strong>${fmt(lucro_total)}</strong></div>
        <div>Retorno sobre investimento: <strong>${isFinite(retorno_percent)?retorno_percent.toFixed(2):'0.00'}%</strong></div>
      `;

      document.getElementById('result').style.display = 'block';
    }

    // attach
    document.getElementById('calcBtn').addEventListener('click', calcular);
  </script>
</body>
</html>
