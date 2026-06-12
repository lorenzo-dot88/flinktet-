# flinktet
flinktet dashboard
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Simulador de inversión</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&family=Syne:wght@600;700&display=swap" rel="stylesheet">

<style>
@media (max-width: 680px){
  body{padding:12px !important;}
  .sim-grid{grid-template-columns:1fr !important;}
  .kpi-grid{grid-template-columns:1fr !important;}
  .control-row{display:block !important;}
  .control-row label{display:block;min-width:0 !important;margin-bottom:6px;}
  .control-row input{width:100%;box-sizing:border-box;}
  .control-row span{display:block;min-width:0 !important;text-align:left !important;margin-top:4px;}
  table{display:block;overflow-x:auto;white-space:nowrap;}
}
button:focus-visible,input:focus-visible{outline:3px solid #04E5E5;outline-offset:3px;}
</style>
</head>
<body style="margin:0;padding:24px;background:#f8f9fa;min-height:100vh;display:flex;justify-content:center;align-items:flex-start;">

<div style="font-family:'DM Sans',sans-serif;background:#ffffff;color:#17293b;padding:28px 24px;border-radius:16px;max-width:820px;width:100%;box-sizing:border-box;">

<!-- PESTAÑAS -->
<div role="tablist" aria-label="Secciones del simulador" style="display:flex;border-bottom:2px solid #E8ECF0;margin-bottom:28px;">
  <button id="t1" type="button" role="tab" aria-selected="true" aria-controls="tab-sim" onclick="switchTab('sim')" style="font-family:'DM Sans',sans-serif;font-size:14px;font-weight:600;color:#17293b;background:none;border:none;border-bottom:3px solid #04E5E5;padding:0 32px 12px 0;margin-bottom:-2px;cursor:pointer;white-space:nowrap;">Simulador</button>
  <button id="t2" type="button" role="tab" aria-selected="false" aria-controls="tab-met" onclick="switchTab('met')" style="font-family:'DM Sans',sans-serif;font-size:14px;font-weight:400;color:#a0a8b4;background:none;border:none;border-bottom:3px solid transparent;padding:0 0 12px 0;margin-bottom:-2px;cursor:pointer;white-space:nowrap;">Cómo se calcula</button>
</div>

<!-- TAB SIMULADOR -->
<div id="tab-sim" role="tabpanel" aria-labelledby="t1">

  <div class="control-row" style="margin-bottom:16px;display:flex;align-items:center;gap:12px;">
    <label for="s-cap" style="font-size:13px;color:#6b7888;min-width:195px;flex-shrink:0;">Capital inicial</label>
    <input id="s-cap" oninput="run()" style="flex:1;accent-color:#04E5E5;cursor:pointer;" max="200000" min="5000" step="5000" type="range" value="30000">
    <span id="v-cap" style="font-size:14px;font-weight:500;min-width:90px;text-align:right;white-space:nowrap;"></span>
  </div>
  <div class="control-row" style="margin-bottom:16px;display:flex;align-items:center;gap:12px;">
    <label for="s-ret" style="font-size:13px;color:#6b7888;min-width:195px;flex-shrink:0;">Rentabilidad anual estimada</label>
    <input id="s-ret" oninput="run()" style="flex:1;accent-color:#04E5E5;cursor:pointer;" max="15" min="3" step="0.5" type="range" value="7">
    <span id="v-ret" style="font-size:14px;font-weight:500;min-width:90px;text-align:right;"></span>
  </div>
  <div class="control-row" style="margin-bottom:16px;display:flex;align-items:center;gap:12px;">
    <label for="s-ops" style="font-size:13px;color:#6b7888;min-width:195px;flex-shrink:0;">Rebalanceos al año</label>
    <input id="s-ops" oninput="run()" style="flex:1;accent-color:#04E5E5;cursor:pointer;" max="12" min="1" step="1" type="range" value="5">
    <span id="v-ops" style="font-size:14px;font-weight:500;min-width:90px;text-align:right;"></span>
  </div>
  <div class="control-row" style="margin-bottom:16px;display:flex;align-items:center;gap:12px;">
    <label for="s-rot" style="font-size:13px;color:#6b7888;min-width:195px;flex-shrink:0;">Rotación por rebalanceo</label>
    <input id="s-rot" oninput="run()" style="flex:1;accent-color:#04E5E5;cursor:pointer;" max="100" min="10" step="10" type="range" value="100">
    <span id="v-rot" style="font-size:14px;font-weight:500;min-width:90px;text-align:right;"></span>
  </div>
  <div class="control-row" style="margin-bottom:24px;display:flex;align-items:center;gap:12px;">
    <label for="s-yrs" style="font-size:13px;color:#6b7888;min-width:195px;flex-shrink:0;">Horizonte de inversión</label>
    <input id="s-yrs" oninput="run()" style="flex:1;accent-color:#04E5E5;cursor:pointer;" max="40" min="5" step="1" type="range" value="15">
    <span id="v-yrs" style="font-size:14px;font-weight:500;min-width:90px;text-align:right;"></span>
  </div>

  <div style="font-size:11px;font-weight:500;text-transform:uppercase;letter-spacing:.1em;color:#04b8b8;margin-bottom:14px;">Comparar con</div>

  <div style="display:flex;gap:8px;margin-bottom:20px;flex-wrap:wrap;">
    <button id="b-b1" type="button" aria-pressed="true" onclick="setBroker('b1')" style="font-size:13px;font-weight:500;padding:8px 20px;border-radius:8px;border:1.5px solid #04B8B8;background:#04E5E5;color:#0a1624;cursor:pointer;white-space:nowrap;">Broker 1</button>
    <button id="b-b2" type="button" aria-pressed="false" onclick="setBroker('b2')" style="font-size:13px;font-weight:500;padding:8px 20px;border-radius:8px;border:1.5px solid #D0D8E4;background:#ffffff;color:#5c6878;cursor:pointer;white-space:nowrap;">Broker 2</button>
    <button id="b-b3" type="button" aria-pressed="false" onclick="setBroker('b3')" style="font-size:13px;font-weight:500;padding:8px 20px;border-radius:8px;border:1.5px solid #D0D8E4;background:#ffffff;color:#5c6878;cursor:pointer;white-space:nowrap;">Broker 3</button>
  </div>

  <div id="warn" style="display:none;background:#FEF2F2;border:1px solid #FECACA;border-radius:8px;padding:10px 14px;font-size:12px;color:#c94b4b;line-height:1.55;margin-bottom:16px;">Con estos parámetros el Unit Linked no muestra ventaja neta frente al broker seleccionado. Modificar rentabilidad, rotación, horizonte o costes puede cambiar el resultado.</div>

  <div class="sim-grid" style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:28px;">

    <!-- Broker -->
    <div style="background:#F4F7FA;border-radius:12px;border:1px solid #E8ECF0;padding:18px 16px 14px;box-sizing:border-box;">
      <div id="bname" style="font-size:13px;font-weight:500;color:#17293b;margin-bottom:12px;padding-bottom:10px;border-bottom:1px solid #E8ECF0;"></div>
      <div style="display:flex;justify-content:space-between;align-items:center;padding:7px 0;border-bottom:1px solid #EBF0F5;font-size:13px;">
        <span style="color:#6b7888;">Comisiones de compra y venta</span>
        <span id="v-c1" style="font-weight:500;color:#d04545;"></span>
      </div>
      <div style="display:flex;justify-content:space-between;align-items:center;padding:7px 0;border-bottom:1px solid #EBF0F5;font-size:13px;">
        <span style="color:#6b7888;">Custodia anual</span>
        <span id="v-cu1" style="font-weight:500;color:#d04545;"></span>
      </div>
      <div style="display:flex;justify-content:space-between;align-items:center;padding:7px 0;font-size:13px;">
        <span style="color:#6b7888;">IRPF por rebalanceos</span>
        <span id="v-tx1" style="font-weight:500;color:#d04545;"></span>
      </div>
      <div style="display:flex;justify-content:space-between;align-items:center;padding:10px 0 6px;border-top:1.5px solid #D0D8E4;margin-top:8px;font-size:14px;font-weight:500;">
        Coste año 1
        <span id="v-tot" style="color:#d04545;"></span>
      </div>
      <div id="bnote" style="margin-top:12px;padding-top:10px;border-top:1px solid #EBF0F5;font-size:11.5px;color:#9ba6b4;line-height:1.55;"></div>
    </div>

    <!-- Producto -->
    <div style="background:#F4F7FA;border-radius:12px;border:1px solid #E8ECF0;padding:18px 16px 14px;box-sizing:border-box;">
      <div style="font-size:13px;font-weight:500;color:#17293b;margin-bottom:12px;padding-bottom:10px;border-bottom:1px solid #E8ECF0;">Seguro Unit Linked (1% anual)</div>
      <div style="display:flex;justify-content:space-between;align-items:center;padding:7px 0;border-bottom:1px solid #EBF0F5;font-size:13px;">
        <span style="color:#6b7888;">Compras de ETFs</span><span style="font-weight:500;color:#c8d4dc;">0 €</span>
      </div>
      <div style="display:flex;justify-content:space-between;align-items:center;padding:7px 0;border-bottom:1px solid #EBF0F5;font-size:13px;">
        <span style="color:#6b7888;">Ventas de ETFs</span><span style="font-weight:500;color:#c8d4dc;">0 €</span>
      </div>
      <div style="display:flex;justify-content:space-between;align-items:center;padding:7px 0;border-bottom:1px solid #EBF0F5;font-size:13px;">
        <span style="color:#6b7888;">IRPF intermedio simulado</span><span style="font-weight:500;color:#c8d4dc;">0 €</span>
      </div>
      <div style="display:flex;justify-content:space-between;align-items:center;padding:7px 0;font-size:13px;">
        <span style="color:#6b7888;">Comisión anual (1% póliza)</span>
        <span id="v-ulf2" style="font-weight:500;color:#04b8b8;"></span>
      </div>
      <div style="display:flex;justify-content:space-between;align-items:center;padding:10px 0 6px;border-top:1.5px solid #D0D8E4;margin-top:8px;font-size:14px;font-weight:500;">
        Coste año 1
        <span id="v-ulfT" style="color:#04b8b8;"></span>
      </div>
      <div style="margin-top:12px;padding-top:10px;border-top:1px solid #EBF0F5;font-size:11.5px;color:#9ba6b4;line-height:1.55;">Compra y vende activos dentro de la póliza sin tributación intermedia solo si la póliza cumple los requisitos legales aplicables; el modelo asume que se cumplen.</div>
    </div>

  </div>

  <div style="font-size:11px;font-weight:500;text-transform:uppercase;letter-spacing:.1em;color:#04b8b8;display:flex;align-items:center;gap:10px;margin-bottom:12px;">
    Patrimonio neto si liquidas a <span id="v-yrL" style="margin:0 3px;">15</span> años
  </div>

  <div style="display:flex;gap:20px;font-size:12px;color:#6b7888;margin-bottom:12px;flex-wrap:wrap;">
    <span style="display:flex;align-items:center;gap:7px;"><span style="width:18px;height:3px;background:#04B8B8;border-radius:2px;display:inline-block;"></span>Unit Linked</span>
    <span style="display:flex;align-items:center;gap:7px;"><span style="width:18px;height:3px;background:#A0AABB;border-radius:2px;display:inline-block;"></span><span id="v-lb">Broker 1</span></span>
  </div>

  <div style="position:relative;width:100%;height:260px;margin-bottom:20px;">
    <canvas id="chart-main"></canvas>
    <div id="chart-fallback" style="display:none;position:absolute;inset:0;align-items:center;justify-content:center;text-align:center;padding:24px;background:#F4F7FA;border:1px dashed #D0D8E4;border-radius:10px;color:#6b7888;font-size:12px;line-height:1.6;box-sizing:border-box;">El gráfico no se ha podido cargar porque la librería externa de visualización no está disponible. Los importes calculados sí se muestran en las tarjetas.</div>
  </div>

  <div class="kpi-grid" style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px;margin-bottom:24px;">
    <div style="background:#F0F4F8;border:1px solid #DDE3EA;border-radius:12px;padding:16px;box-sizing:border-box;">
      <div id="v-pb-l" style="font-size:12px;color:#8a9ab0;margin-bottom:6px;">Patrimonio Broker 1</div>
      <div id="v-pb-v" style="font-family:'Syne',sans-serif;font-size:20px;font-weight:bold;color:#17293b;margin-bottom:4px;"></div>
      <div style="font-size:11px;color:#8a9ab0;line-height:1.4;">Tras costes, tributación anual y liquidación final</div>
    </div>
    <div style="background:#F0F4F8;border:1px solid #DDE3EA;border-radius:12px;padding:16px;box-sizing:border-box;">
      <div style="font-size:12px;color:#8a9ab0;margin-bottom:6px;">Neto Unit Linked</div>
      <div id="v-pm-v" style="font-family:'Syne',sans-serif;font-size:20px;font-weight:bold;color:#17293b;margin-bottom:4px;"></div>
      <div style="font-size:11px;color:#8a9ab0;line-height:1.4;">Neto del impuesto estimado al rescate</div>
    </div>
    <div style="background:#17293B;border:1px solid rgba(4,229,229,.2);border-radius:12px;padding:16px;box-sizing:border-box;">
      <div style="font-size:12px;color:#04e5e5;font-weight:500;margin-bottom:6px;">Diferencia neta</div>
      <div id="v-pe-v" style="font-family:'Syne',sans-serif;font-size:20px;font-weight:bold;color:#ffffff;margin-bottom:4px;"></div>
      <div style="font-size:11px;color:#8a9ab0;line-height:1.4;">Diferencia neta tras liquidar ambos productos</div>
    </div>
  </div>

  <!-- DISCLAIMER SIMULADOR -->
  <div style="background:#FFF8F0;border:1px solid #FFD9AA;border-radius:10px;padding:16px 18px;">
    <div style="font-size:11px;font-weight:600;color:#92400E;margin-bottom:10px;text-transform:uppercase;letter-spacing:.06em;">⚠️  Aviso importante</div>
    <p style="font-size:12px;color:#6B4A1E;line-height:1.7;margin:0 0 8px 0;">Esta simulación es meramente orientativa y no constituye una recomendación de inversión. Los resultados se basan en supuestos y estimaciones de costes que pueden diferir de las condiciones reales de mercado. El simulador no incorpora todas las variables ni costes posibles, por lo que los resultados no representan escenarios reales ni garantizados.</p>
    <p style="font-size:12px;color:#6B4A1E;line-height:1.7;margin:0;">Simulador independiente, no afiliado ni respaldado por ninguna entidad financiera. Toda inversión conlleva riesgos, incluida la posible pérdida del capital invertido. El producto comparado es un seguro de vida Unit Linked en el que el tomador puede asumir el riesgo de la inversión. La simulación presupone una póliza que permite diferimiento fiscal hasta rescate conforme a las condiciones legales aplicables; si la póliza no cumple esos requisitos, podría existir imputación fiscal anual. La supervisión por la Dirección General de Seguros y Fondos de Pensiones (DGSFP) no implica garantía de rentabilidad ni de capital.</p>
  </div>

</div>
<!-- /tab simulador -->

<!-- TAB METODOLOGÍA -->
<div id="tab-met" role="tabpanel" aria-labelledby="t2" style="display:none;">
  <p style="font-size:14px;color:#5c6878;line-height:1.75;margin-bottom:24px;border-left:3px solid #04E5E5;padding-left:14px;">Este simulador compara el coste total de una cartera de ETFs en un broker tradicional frente a una póliza de seguro de inversión Unit Linked. Aquí están todas las fórmulas, supuestos y fuentes.</p>

  <div style="background:#F4F7FA;border-radius:12px;border:1px solid #E8ECF0;padding:20px;margin-bottom:14px;box-sizing:border-box;">
    <span style="display:inline-block;background:rgba(4,184,184,.12);color:#04b8b8;font-size:11px;font-weight:bold;padding:2px 8px;border-radius:4px;margin-bottom:10px;letter-spacing:.06em;">01</span>
    <div style="font-family:'Syne',sans-serif;font-size:15px;font-weight:600;color:#17293b;margin-bottom:4px;">Evolución del patrimonio — Unit Linked</div>
    <div style="font-size:12px;color:#9ba6b4;margin-bottom:14px;">Sin eventos fiscales intermedios en el supuesto modelizado</div>
    <div style="background:#0D1E2E;border-radius:8px;border:1px solid rgba(4,184,184,.15);padding:14px 16px;font-family:monospace;font-size:13px;color:#04e5e5;line-height:1.9;margin-bottom:12px;">P(año N) = P(año N−1) × (1 + r − 0,01)
UL_neto_liquidación = P(año N) − IRPF(P(año N) − prima_inicial)</div>
    <p style="font-size:13px;color:#5c6878;line-height:1.7;"><strong style="color:#8a9ab0;">r</strong> = rentabilidad bruta anual · <strong style="color:#8a9ab0;">0,01</strong> = comisión anual de la póliza (1%). El modelo muestra patrimonio neto tras rescate estimado y presupone que no hay imputación fiscal intermedia por cumplirse las condiciones legales del contrato.</p>
    <div style="background:rgba(245,200,66,.07);border-left:3px solid #F5C842;border-radius:0 8px 8px 0;padding:10px 14px;font-size:12px;color:#a89040;line-height:1.6;margin-top:12px;"><strong style="color:#f5c842;">Supuestos:</strong> El TER de los activos subyacentes está descontado de la rentabilidad bruta introducida. La póliza modelizada cumple las condiciones para diferir la tributación hasta el rescate.</div>
  </div>

  <div style="background:#F4F7FA;border-radius:12px;border:1px solid #E8ECF0;padding:20px;margin-bottom:14px;box-sizing:border-box;">
    <span style="display:inline-block;background:rgba(4,184,184,.12);color:#04b8b8;font-size:11px;font-weight:bold;padding:2px 8px;border-radius:4px;margin-bottom:10px;letter-spacing:.06em;">02</span>
    <div style="font-family:'Syne',sans-serif;font-size:15px;font-weight:600;color:#17293b;margin-bottom:4px;">Evolución del patrimonio — Broker</div>
    <div style="font-size:12px;color:#9ba6b4;margin-bottom:14px;">Costes, FIFO e impuestos descontados del resultado neto</div>
    <div style="background:#0D1E2E;border-radius:8px;border:1px solid rgba(4,184,184,.15);padding:14px 16px;font-family:monospace;font-size:12px;color:#04e5e5;line-height:1.9;margin-bottom:12px;white-space:pre-wrap;">Para cada rebalanceo:
1) La cartera crece por la rentabilidad del periodo.
2) Se vende rotación% del valor de cartera.
3) Las participaciones vendidas se identifican por FIFO en el modelo agregado.
4) ganancia_realizada = valor_venta − gasto_venta − coste_adquisición_FIFO
5) ganancia_neta_anual = suma de ganancias/pérdidas realizadas del ejercicio
impuesto = IRPF_progresivo(max(ganancia_neta_anual, 0))
6) La recompra crea un nuevo lote con coste de adquisición = importe_comprado + gasto_compra.

Cada año:
coste_externo_acumulado += impuesto_anual + custodia_anual

Al final del horizonte o en cada año del gráfico:
Broker_neto = valor_cartera − costes_externos_acumulados
              − gasto_venta_final − IRPF(plusvalía_no_realizada)
Unit_Linked_neto = valor_póliza − IRPF(valor_póliza − prima_inicial)</div>
    <div style="background:rgba(245,200,66,.07);border-left:3px solid #F5C842;border-radius:0 8px 8px 0;padding:10px 14px;font-size:12px;color:#a89040;line-height:1.6;"><strong style="color:#f5c842;">Cambio incorporado:</strong> ya no se usa ganancia anual × rotación. El impuesto del broker se calcula por ventas reales de lotes FIFO; las ganancias se agregan por año antes de aplicar la escala progresiva, e incorporan gastos de venta y compra en la base fiscal.</div>
  </div>

  <div style="background:#F4F7FA;border-radius:12px;border:1px solid #E8ECF0;padding:20px;margin-bottom:14px;box-sizing:border-box;">
    <span style="display:inline-block;background:rgba(4,184,184,.12);color:#04b8b8;font-size:11px;font-weight:bold;padding:2px 8px;border-radius:4px;margin-bottom:10px;letter-spacing:.06em;">03</span>
    <div style="font-family:'Syne',sans-serif;font-size:15px;font-weight:600;color:#17293b;margin-bottom:4px;">Costes de broker</div>
    <div style="font-size:12px;color:#9ba6b4;margin-bottom:14px;">Tarifas oficiales publicadas. Comisión por rebalanceo = compra + venta. Cada broker tiene una estructura de coste distinta.</div>
    <table style="width:100%;border-collapse:collapse;font-size:13px;">
      <tr><th style="text-align:left;padding:8px 10px;color:#9ba6b4;font-size:11px;text-transform:uppercase;letter-spacing:.06em;border-bottom:1px solid #E8ECF0;font-weight:500;">Broker</th><th style="text-align:left;padding:8px 10px;color:#9ba6b4;font-size:11px;text-transform:uppercase;letter-spacing:.06em;border-bottom:1px solid #E8ECF0;font-weight:500;">Comisión por rebalanceo</th><th style="text-align:left;padding:8px 10px;color:#9ba6b4;font-size:11px;text-transform:uppercase;letter-spacing:.06em;border-bottom:1px solid #E8ECF0;font-weight:500;">Custodia anual</th></tr>
      <tr><td style="padding:9px 10px;color:#17293b;font-weight:500;border-bottom:1px solid #EEF2F5;">Broker 1<br><span style="font-weight:400;color:#9ba6b4;font-size:11px;">comisión plana</span></td><td style="padding:9px 10px;color:#5c6878;border-bottom:1px solid #EEF2F5;">2 € (1 € por orden, compra y venta)</td><td style="padding:9px 10px;color:#5c6878;border-bottom:1px solid #EEF2F5;">—</td></tr>
      <tr><td style="padding:9px 10px;color:#17293b;font-weight:500;border-bottom:1px solid #EEF2F5;">Broker 2<br><span style="font-weight:400;color:#9ba6b4;font-size:11px;">comisión porcentual</span></td><td style="padding:9px 10px;color:#5c6878;border-bottom:1px solid #EEF2F5;">2 × mín(máx(3 € + 0,10% × importe, 3 €), 20 €)</td><td style="padding:9px 10px;color:#5c6878;border-bottom:1px solid #EEF2F5;">—</td></tr>
      <tr><td style="padding:9px 10px;color:#17293b;font-weight:500;">Broker 3<br><span style="font-weight:400;color:#9ba6b4;font-size:11px;">tramos + custodia</span></td><td style="padding:9px 10px;color:#5c6878;">2 × (3 € hasta 2.000 €; 6 € hasta 15.000 €; 0,25% por encima)</td><td style="padding:9px 10px;color:#5c6878;">0,25% (mín. 20 €)</td></tr>
    </table>
    <div style="background:rgba(245,200,66,.07);border-left:3px solid #F5C842;border-radius:0 8px 8px 0;padding:10px 14px;font-size:12px;color:#a89040;line-height:1.6;margin-top:12px;"><strong style="color:#f5c842;">La diferencia clave:</strong> solo el Broker 3 cobra custodia. Es un coste anual sobre todo el patrimonio que se paga aunque no operes — el único coste estructural que se acumula con el tiempo y que ni el Broker 1 ni el 2 tienen.</div>
  </div>

  <div style="background:#F4F7FA;border-radius:12px;border:1px solid #E8ECF0;padding:20px;margin-bottom:14px;box-sizing:border-box;">
    <span style="display:inline-block;background:rgba(4,184,184,.12);color:#04b8b8;font-size:11px;font-weight:bold;padding:2px 8px;border-radius:4px;margin-bottom:10px;letter-spacing:.06em;">04</span>
    <div style="font-family:'Syne',sans-serif;font-size:15px;font-weight:600;color:#17293b;margin-bottom:4px;">El spread bid-ask no se modela — y por qué</div>
    <div style="font-size:12px;color:#9ba6b4;margin-bottom:14px;">Es un coste de mercado, no una tarifa, y se excluye bajo un supuesto de ejecución equivalente</div>
    <p style="font-size:13px;color:#5c6878;line-height:1.7;">El spread (la diferencia entre el precio de compra y el de venta) es un coste real de mercado, pero <strong style="color:#04b8b8;">no es un cargo del broker</strong>: está implícito en el precio de ejecución. Lo paga cualquiera que opere un ETF, en cualquier centro de negociación.</p>
    <p style="font-size:13px;color:#5c6878;line-height:1.7;margin-top:10px;">No lo incluimos como variable independiente porque el modelo presupone <strong style="color:#04b8b8;">misma cartera, misma liquidez y ejecución comparable</strong> entre broker y seguro Unit Linked. Si la ejecución, el centro de negociación o los activos subyacentes difieren, el spread podría no ser equivalente y debería añadirse al análisis.</p>
    <div style="background:rgba(245,200,66,.07);border-left:3px solid #F5C842;border-radius:0 8px 8px 0;padding:10px 14px;font-size:12px;color:#a89040;line-height:1.6;margin-top:12px;"><strong style="color:#f5c842;">Referencia:</strong> El spread puede ser bajo en ETFs líquidos, pero depende del ETF, mercado, horario, tamaño de orden y centro de ejecución. Se excluye solo bajo el supuesto de ejecución equivalente.</div>
  </div>

  <div style="background:#F4F7FA;border-radius:12px;border:1px solid #E8ECF0;padding:20px;margin-bottom:14px;box-sizing:border-box;">
    <span style="display:inline-block;background:rgba(4,184,184,.12);color:#04b8b8;font-size:11px;font-weight:bold;padding:2px 8px;border-radius:4px;margin-bottom:10px;letter-spacing:.06em;">05</span>
    <div style="font-family:'Syne',sans-serif;font-size:15px;font-weight:600;color:#17293b;margin-bottom:4px;">IRPF — escala progresiva del ahorro usada en el modelo (2025)</div>
    <div style="font-size:12px;color:#9ba6b4;margin-bottom:14px;">Aplicada sobre el saldo anual positivo de ganancias realizadas y sobre la liquidación final estimada</div>
    <div style="background:#0D1E2E;border-radius:8px;border:1px solid rgba(4,184,184,.15);padding:14px 16px;font-family:monospace;font-size:12px;color:#04e5e5;line-height:1.9;margin-bottom:12px;white-space:pre-wrap;">Hasta 6.000 €    → 19%
Hasta 50.000 €   → 21% (sobre el exceso de 6.000 €)
Hasta 200.000 €  → 23% (sobre el exceso de 50.000 €)
Hasta 300.000 €  → 27% (sobre el exceso de 200.000 €)
Más de 300.000 € → 30% (sobre el exceso de 300.000 €)</div>
    <p style="font-size:13px;color:#5c6878;line-height:1.7;">En el broker: en cada venta simulada se calcula la ganancia realizada de los lotes vendidos por FIFO. En el Unit Linked: se estima una sola tributación al rescate sobre la diferencia entre valor de rescate y prima inicial. El gráfico compara importes netos después de liquidar ambos vehículos, bajo los supuestos simplificados descritos.</p>
    <div style="background:rgba(245,200,66,.07);border-left:3px solid #F5C842;border-radius:0 8px 8px 0;padding:10px 14px;font-size:12px;color:#a89040;line-height:1.6;margin-top:12px;"><strong style="color:#f5c842;">Nota:</strong> El gráfico muestra importes netos suponiendo liquidación en cada año: el broker paga el IRPF pendiente por plusvalías no realizadas y el Unit Linked paga el IRPF estimado al rescate.</div>
  </div>

  <div style="background:#F4F7FA;border-radius:12px;border:1px solid #E8ECF0;padding:20px;margin-bottom:14px;box-sizing:border-box;">
    <span style="display:inline-block;background:rgba(4,184,184,.12);color:#04b8b8;font-size:11px;font-weight:bold;padding:2px 8px;border-radius:4px;margin-bottom:10px;letter-spacing:.06em;">06</span>
    <div style="font-family:'Syne',sans-serif;font-size:15px;font-weight:600;color:#17293b;margin-bottom:4px;">Lo que este simulador no modela</div>
    <div style="font-size:12px;color:#9ba6b4;margin-bottom:14px;">Transparencia total sobre las limitaciones</div>
    <table style="width:100%;border-collapse:collapse;font-size:13px;">
      <tr><th style="text-align:left;padding:8px 10px;color:#9ba6b4;font-size:11px;text-transform:uppercase;letter-spacing:.06em;border-bottom:1px solid #E8ECF0;font-weight:500;">Factor no modelado</th><th style="text-align:left;padding:8px 10px;color:#9ba6b4;font-size:11px;text-transform:uppercase;letter-spacing:.06em;border-bottom:1px solid #E8ECF0;font-weight:500;">Por qué</th></tr>
      <tr><td style="padding:9px 10px;color:#17293b;font-weight:500;border-bottom:1px solid #EEF2F5;">TER de los ETFs</td><td style="padding:9px 10px;color:#5c6878;border-bottom:1px solid #EEF2F5;">Se presupone equivalente en ambos productos; si los subyacentes o costes internos difieren, debe incorporarse</td></tr>
      <tr><td style="padding:9px 10px;color:#17293b;font-weight:500;border-bottom:1px solid #EEF2F5;">Prima seguro de vida</td><td style="padding:9px 10px;color:#5c6878;border-bottom:1px solid #EEF2F5;">Variable según edad y capital; específica de cada contrato</td></tr>
      <tr><td style="padding:9px 10px;color:#17293b;font-weight:500;border-bottom:1px solid #EEF2F5;">Cartera multi-ETF con pesos objetivo</td><td style="padding:9px 10px;color:#5c6878;border-bottom:1px solid #EEF2F5;">Se usa una cartera agregada; una versión per-ETF permitiría simular lotes FIFO por ISIN y ventas por activo</td></tr>
      <tr><td style="padding:9px 10px;color:#17293b;font-weight:500;border-bottom:1px solid #EEF2F5;">Fiscalidad detallada de pérdidas</td><td style="padding:9px 10px;color:#5c6878;border-bottom:1px solid #EEF2F5;">No modela reglas antiaplicación por recompra de valores homogéneos ni arrastre de pérdidas a ejercicios futuros</td></tr>
      <tr><td style="padding:9px 10px;color:#17293b;font-weight:500;border-bottom:1px solid #EEF2F5;">Validación contractual del Unit Linked</td><td style="padding:9px 10px;color:#5c6878;border-bottom:1px solid #EEF2F5;">Se asume que la póliza cumple los requisitos para no imputar rendimientos anualmente</td></tr>
      <tr><td style="padding:9px 10px;color:#17293b;font-weight:500;border-bottom:1px solid #EEF2F5;">Custodia / inactividad del broker</td><td style="padding:9px 10px;color:#5c6878;border-bottom:1px solid #EEF2F5;">Varía por broker, mercado, actividad y condiciones de la cuenta; solo se incluyen las tarifas parametrizadas</td></tr>
      <tr><td style="padding:9px 10px;color:#17293b;font-weight:500;border-bottom:1px solid #EEF2F5;">Aportaciones periódicas</td><td style="padding:9px 10px;color:#5c6878;border-bottom:1px solid #EEF2F5;">Se asume capital inicial único por simplicidad</td></tr>
      <tr><td style="padding:9px 10px;color:#17293b;font-weight:500;">Rentabilidad variable</td><td style="padding:9px 10px;color:#5c6878;">No se simulan secuencias de rentabilidad; la volatilidad puede modificar ventas, bases fiscales y resultado neto</td></tr>
    </table>
  </div>

  <!-- DISCLAIMER CÓMO SE CALCULA -->
  <div style="background:#F4F7FA;border-radius:10px;border:1px solid #E2E8F0;padding:16px 18px;">
    <div style="font-size:11px;font-weight:600;color:#374151;margin-bottom:10px;text-transform:uppercase;letter-spacing:.06em;">Supuestos del modelo y limitaciones</div>
    <ul style="font-size:12px;color:#5c6878;line-height:1.8;padding-left:18px;margin:0;">
      <li>Comisiones parametrizadas para cada broker de ejemplo. Antes de publicar, deben sustituirse por tarifas oficiales vigentes y verificadas del proveedor concreto.</li>
      <li>El spread bid-ask no se modela: es un coste de mercado implícito y se presupone equivalente solo si ambos productos operan los mismos activos con ejecución comparable. Si no se cumple ese supuesto, debe añadirse como coste diferencial.</li>
      <li>Comisión del seguro Unit Linked: 1% anual sobre la póliza.</li>
      <li>La fiscalidad aplicada es una simplificación y puede variar según la situación individual, el tipo exacto de producto, la residencia fiscal, la normativa vigente y los cambios futuros.</li>
      <li>El simulador no incluye todos los costes ni variables de mercado; sí incorpora FIFO, comisiones en el cálculo fiscal y una liquidación final equivalente para ambos vehículos.</li>
      <li>El diferimiento fiscal del Unit Linked se muestra como supuesto contractual: no todos los seguros de vida en los que el tomador asume riesgo reciben necesariamente el mismo tratamiento.</li>
      <li>Los impuestos anuales y la custodia del broker se descuentan del resultado económico neto como salidas de caja; no alteran artificialmente la base fiscal de los lotes. No se modela una venta adicional específica para financiar esos pagos.</li>
      <li>Se asume una rentabilidad constante a efectos de simulación, lo cual no refleja el comportamiento real de los mercados.</li>
      <li>Este simulador no tiene en cuenta la situación financiera, objetivos de inversión o perfil de riesgo del usuario, por lo que no constituye asesoramiento personalizado.</li>
    </ul>
  </div>

</div>
<!-- /tab metodología -->

</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<script>
var AB="b1", CH=null;

/* Modelo fiscal revisado:
   - Broker: cada rebalanceo vende la fraccion indicada de la cartera.
   - Las participaciones vendidas se identifican por FIFO en el modelo agregado.
   - La ganancia realizada = valor de transmision neto de gastos de venta - coste de adquisicion FIFO.
   - Las comisiones de compra aumentan el coste de adquisicion del nuevo lote.
   - Las ganancias y perdidas realizadas se agregan por ejercicio antes de aplicar la tarifa progresiva del ahorro sobre el saldo positivo.
   - Los impuestos anuales y la custodia se descuentan del resultado economico neto como salidas de caja, sin modificar artificialmente la base fiscal de los lotes.
   - Al final del horizonte se simula la liquidacion de ambas carteras para comparar neto contra neto.
*/

var UL_FEE = 0.01;
var EPS = 1e-8;

var BR={
  b1:{label:"Broker 1",comF:function(a){return 2;},cust:0,
      note:"Comision plana minima por rebalanceo completo. Sin custodia. El impacto fiscal se calcula por lotes FIFO y no como una proporcion de la ganancia anual."},
  b2:{label:"Broker 2",comF:function(a){return 2*Math.min(Math.max(3+0.001*Math.max(a,0),3),20);},cust:0,
      note:"Comision porcentual por rebalanceo completo, con minimo y maximo. Sin custodia. Las comisiones se incorporan al calculo fiscal: venta como menor transmision y compra como mayor coste de adquisicion."},
  b3:{label:"Broker 3",comF:function(a){return 2*santanderOp(a);},cust:0.0025,
      note:"Tramos fijos por operacion hasta 15.000 euros y porcentaje por encima, mas custodia anual del 0,25%. La custodia se descuenta del resultado neto anual."}
};

function santanderOp(imp){
  imp=Math.max(imp||0,0);
  if(imp<=2000)return 3;
  if(imp<=15000)return 6;
  return 0.0025*imp;
}

function irpf(g){
  if(!isFinite(g)||g<=0)return 0;
  var brackets=[[6000,0.19],[50000,0.21],[200000,0.23],[300000,0.27],[1e15,0.30]];
  var tax=0, prev=0;
  for(var i=0;i<brackets.length;i++){
    var cap=brackets[i][0], rate=brackets[i][1];
    if(g<=prev)break;
    tax+=(Math.min(g,cap)-prev)*rate;
    prev=cap;
  }
  return tax;
}

function fmt(v){
  v = isFinite(v) ? v : 0;
  return Math.round(v).toLocaleString("es-ES")+"\u00A0€";
}
function id(x){return document.getElementById(x);}
function totalValue(lots){return lots.reduce(function(s,l){return s+l.v;},0);}
function totalBasis(lots){return lots.reduce(function(s,l){return s+l.b;},0);}
function cloneLots(lots){return lots.map(function(l){return {v:l.v,b:l.b};});}

function growLots(lots, rate){
  lots.forEach(function(l){
    l.v=Math.max(l.v*(1+rate),0);
  });
}

function normalizeLots(lots){
  for(var i=lots.length-1;i>=0;i--){
    if(!isFinite(lots[i].v)||lots[i].v<EPS) lots.splice(i,1);
    else if(!isFinite(lots[i].b)) lots[i].b=0;
  }
  return lots;
}

function sellFIFO(lots, sellValue, sellFee){
  var remaining=Math.min(Math.max(sellValue||0,0), totalValue(lots));
  var basisSold=0, grossSold=remaining;
  while(remaining>EPS && lots.length){
    var lot=lots[0];
    var take=Math.min(lot.v,remaining);
    var frac=lot.v>0 ? take/lot.v : 1;
    basisSold += lot.b*frac;
    lot.v -= take;
    lot.b -= lot.b*frac;
    remaining -= take;
    if(lot.v<=EPS) lots.shift();
  }
  normalizeLots(lots);
  var gain = grossSold - Math.max(sellFee||0,0) - basisSold;
  return {gain:gain,basisSold:basisSold,grossSold:grossSold};
}

function liquidationTaxBroker(lots, broker){
  var gross=totalValue(lots);
  if(gross<=EPS)return {tax:0,fee:0,net:0,gain:0};
  var sellFee=Math.min(broker.comF(gross)/2,gross);
  var gain=Math.max(0, gross - sellFee - totalBasis(lots));
  var tax=irpf(gain);
  return {tax:tax,fee:sellFee,net:Math.max(gross-sellFee-tax,0),gain:gain};
}

function simulate(P,r,ops,rot,T,broker){
  P=Math.max(P||0,0);
  r=isFinite(r)?r:0;
  ops=Math.max(parseInt(ops,10)||1,1);
  rot=Math.min(Math.max(rot||0,0),1);
  T=Math.max(parseInt(T,10)||1,1);

  var lots=[{v:P,b:P}], Pm=P;
  var bNet=[P], mNet=[P], bGross=[P], mGross=[P];
  var annualTaxPaid=0, brokerCommissions=0, brokerCustody=0, externalBrokerCosts=0;
  var period=Math.pow(Math.max(1+r,0),1/ops)-1;

  for(var y=1;y<=T;y++){
    var annualRealizedGain=0;
    for(var k=0;k<ops;k++){
      growLots(lots,period);
      normalizeLots(lots);
      var pv=totalValue(lots);
      if(pv<=EPS || rot<=0) continue;

      var sellAmount=pv*rot;
      var roundTrip=Math.min(Math.max(broker.comF(sellAmount),0), sellAmount);
      var sellFee=roundTrip/2;
      var buyFee=roundTrip/2;
      var sale=sellFIFO(lots,sellAmount,sellFee);
      annualRealizedGain += sale.gain;
      brokerCommissions += sellFee + buyFee;

      var saleNetProceeds=Math.max(sale.grossSold-sellFee,0);
      var boughtValue=Math.max(saleNetProceeds-buyFee,0);
      var acquisitionCost=boughtValue+buyFee;
      if(boughtValue>EPS) lots.push({v:boughtValue,b:acquisitionCost});
    }

    var tax=irpf(Math.max(annualRealizedGain,0));
    var cust=broker.cust>0 ? Math.max(totalValue(lots)*broker.cust,20) : 0;
    annualTaxPaid += tax;
    brokerCustody += cust;
    externalBrokerCosts += tax + cust;

    Pm=Math.max(Pm*(1+r-UL_FEE),0);

    var liqB=liquidationTaxBroker(cloneLots(lots),broker);
    var brokerNetAfterAllCosts=Math.max(liqB.net-externalBrokerCosts,0);
    var ulTax=irpf(Math.max(Pm-P,0));

    bGross.push(Math.max(totalValue(lots)-externalBrokerCosts,0));
    mGross.push(Pm);
    bNet.push(brokerNetAfterAllCosts);
    mNet.push(Math.max(Pm-ulTax,0));
  }
  return {bNet:bNet,mNet:mNet,bGross:bGross,mGross:mGross,lots:lots,Pm:Pm,totalTaxBroker:annualTaxPaid,totalComm:brokerCommissions,totalCust:brokerCustody,externalBrokerCosts:externalBrokerCosts};
}

function firstYearMetrics(P,r,ops,rot,broker){
  var sim=simulate(P,r,ops,rot,1,broker);
  return {comm:sim.totalComm,cust:sim.totalCust,tax:sim.totalTaxBroker,ulf:P*UL_FEE};
}

function run(){
  var P=parseFloat(id("s-cap").value)||20000;
  var r=(parseFloat(id("s-ret").value)||7)/100;
  var ops=parseInt(id("s-ops").value,10)||6;
  var rot=(parseFloat(id("s-rot").value)||100)/100;
  var T=parseInt(id("s-yrs").value,10)||15;

  id("v-cap").textContent=Math.round(P).toLocaleString("es-ES")+"\u00A0€";
  id("v-ret").textContent=(r*100).toFixed(1)+"%";
  id("v-ops").textContent=ops+"/año";
  id("v-rot").textContent=Math.round(rot*100)+"%";
  id("v-yrs").textContent=T+"\u00A0años";
  id("v-yrL").textContent=T;

  var b=BR[AB];
  var sim=simulate(P,r,ops,rot,T,b);
  var m=firstYearMetrics(P,r,ops,rot,b);
  var finalB=sim.bNet[T], finalM=sim.mNet[T];

  id("bname").textContent=b.label;
  id("v-c1").textContent=fmt(m.comm);
  id("v-cu1").textContent=b.cust>0?fmt(m.cust):"0\u00A0€";
  id("v-tx1").textContent=fmt(m.tax);
  id("v-tot").textContent=fmt(m.comm+m.cust+m.tax);
  id("v-ulf2").textContent=fmt(m.ulf);
  id("v-ulfT").textContent=fmt(m.ulf);
  id("bnote").textContent=b.note;
  id("v-lb").textContent=b.label;
  id("v-pb-l").textContent="Neto "+b.label;

  var ex=finalM-finalB;
  id("v-pb-v").textContent=fmt(finalB);
  id("v-pm-v").textContent=fmt(finalM);
  id("v-pe-v").textContent=(ex>=0?"":"\u2212")+fmt(Math.abs(ex));
  id("v-pe-v").style.color=ex>=0?"#ffffff":"#E05050";
  id("warn").style.display=ex<0?"block":"none";

  var labels=[];
  for(var i=1;i<=T;i++)labels.push("Año "+i);
  if(CH){CH.destroy();CH=null;}
  if(typeof Chart!=="undefined" && id("chart-main") && id("chart-main").getContext){
    CH=new Chart(id("chart-main").getContext("2d"),{
      type:"line",
      data:{labels:labels,datasets:[
        {label:"Unit Linked neto tras rescate",data:sim.mNet.slice(1),borderColor:"#04B8B8",backgroundColor:"rgba(4,184,184,.08)",borderWidth:2.5,pointRadius:0,fill:true,tension:.4},
        {label:b.label+" neto tras liquidacion",data:sim.bNet.slice(1),borderColor:"#A0AABB",backgroundColor:"rgba(0,0,0,0)",borderWidth:2,pointRadius:0,fill:false,tension:.4,borderDash:[6,3]}
      ]},
      options:{
        responsive:true,maintainAspectRatio:false,
        interaction:{mode:"index",intersect:false},
        plugins:{legend:{display:false},tooltip:{backgroundColor:"#17293B",titleColor:"#8A9AB0",bodyColor:"#fff",padding:12,callbacks:{label:function(c){return " "+c.dataset.label+": "+Math.round(c.parsed.y).toLocaleString("es-ES")+"\u00A0€";}}}},
        scales:{
          x:{ticks:{font:{size:11},color:"#9BA6B4",autoSkip:true,maxTicksLimit:9},grid:{color:"rgba(23,41,59,.06)"},border:{display:false}},
          y:{ticks:{font:{size:11},color:"#9BA6B4",callback:function(v){return v>=1e6?(v/1e6).toFixed(1)+"M":Math.round(v/1000)+"k";}},grid:{color:"rgba(23,41,59,.06)"},border:{display:false}}
        }
      }
    });
  }
}

function switchTab(tab){
  id("tab-sim").style.display=tab==="sim"?"block":"none";
  id("tab-met").style.display=tab==="met"?"block":"none";
  id("t1").setAttribute("aria-selected", tab==="sim"?"true":"false");
  id("t2").setAttribute("aria-selected", tab==="met"?"true":"false");
  var on="font-family:DM Sans,sans-serif;font-size:14px;font-weight:600;color:#17293B;background:none;border:none;border-bottom:3px solid #04E5E5;padding:0 32px 12px 0;margin-bottom:-2px;cursor:pointer;white-space:nowrap";
  var off="font-family:DM Sans,sans-serif;font-size:14px;font-weight:400;color:#A0A8B4;background:none;border:none;border-bottom:3px solid transparent;padding:0 0 12px 0;margin-bottom:-2px;cursor:pointer;white-space:nowrap";
  id("t1").style.cssText=tab==="sim"?on:off;
  id("t2").style.cssText=tab==="met"?on:off;
}

function setBroker(b){
  AB=b;
  ["b1","b2","b3"].forEach(function(k){
    var el=id("b-"+k);
    el.setAttribute("aria-pressed", k===b?"true":"false");
    if(k===b){el.style.cssText="font-size:13px;font-weight:500;padding:8px 20px;border-radius:8px;border:1.5px solid #04B8B8;background:#04E5E5;color:#0A1624;cursor:pointer;white-space:nowrap";}
    else{el.style.cssText="font-size:13px;font-weight:500;padding:8px 20px;border-radius:8px;border:1.5px solid #D0D8E4;background:#ffffff;color:#5C6878;cursor:pointer;white-space:nowrap";}
  });
  run();
}

function init(attempt){
  attempt=attempt||0;
  if(typeof Chart==="undefined"){
    if(attempt>=50){
      var fb=id("chart-fallback");
      if(fb)fb.style.display="flex";
      run();
      return;
    }
    setTimeout(function(){init(attempt+1);},80);
    return;
  }
  run();
}
init();
</script>
</body>
</html>
