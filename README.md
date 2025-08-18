# Challenge_Telecom_X
Análisis de evasión de clientes
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <style>
    body { font-family: Arial, sans-serif; max-width: 900px; margin: 30px auto; line-height: 1.6; color: #333; }
    h1, h2 { color: #005b96; }
    h1 { text-align: center; margin-bottom: 10px; }
    h2 { margin-top: 40px; border-bottom: 2px solid #ddd; padding-bottom: 5px; }
    p { margin-bottom: 12px; }
    ul { margin-bottom: 20px; }
    figure { margin: 20px 0; }
    figcaption { font-size: 12px; color: #666; text-align: center; }
    table { border-collapse: collapse; width: 100%; margin: 20px 0; }
    th, td { border: 1px solid #ccc; padding: 8px; text-align: center; }
    th { background: #f2f2f2; }
  </style>
</head>
<body>

  <h1>📊 Informe de Evasión de Clientes (Churn)</h1>
  <p style="text-align:center; color:#777;"></p>

  <!-- Introducción -->
  <h2>🔹 Introducción</h2>
  <p><strong>Objetivo:</strong> Analizar los factores que influyen en la evasión de clientes (<em>churn</em>) en una empresa de telecomunicaciones, identificando patrones de riesgo que permitan implementar estrategias de retención.</p>
  <p><strong>Problema:</strong> La evasión de clientes reduce los ingresos y aumenta los costos de adquisición. Comprender qué variables están asociadas al abandono es clave para mejorar la rentabilidad y fidelizar a los clientes existentes.</p>

  <!-- Limpieza y Tratamiento de Datos -->
  <h2>🔹 Limpieza y Tratamiento de Datos</h2>
  <ul>
    <li>Eliminación de registros duplicados.</li>
    <li>Conversión de columnas numéricas (<code>MonthlyCharges</code>, <code>TotalCharges</code>, <code>tenure</code>) y tratamiento de valores faltantes mediante imputación con la media y moda.</li>
    <li>Estandarización de variables categóricas como <code>Churn</code> y <code>PaperlessBilling</code> en valores “Yes/No” por 1 y 0.</li>
  </ul>

  <!-- Análisis Exploratorio -->
  <h2>🔹 Análisis Exploratorio de Datos (EDA)</h2>
  <p>Se exploraron las distribuciones y patrones de las principales variables:</p>
  <ul>
    <li><strong>Tasa global de churn:</strong> alrededor de 25% (ejemplo típico en telecomunicaciones).</li>
    <li>El churn es más alto en clientes con contratos de mes a mes.</li>
    <li>Los clientes con baja antigüedad (<em>tenure</em>) muestran mayor propensión a abandonar.</li>
    <li>Los cargos mensuales elevados se asocian con mayor probabilidad de churn.</li>
    <li>Los métodos de pago electrónicos y la facturación sin papel presentan tasas más altas de abandono.</li>
  </ul>


  <!-- Conclusiones e Insights -->
  <h2>🔹 Conclusiones e Insights</h2>
  <ul>
    <li>El churn está concentrado en clientes nuevos y con contratos de corto plazo.</li>
    <li>El monto de los cargos mensuales influye significativamente en la decisión de abandonar.</li>
    <li>Los métodos de pago automáticos y la facturación digital se correlacionan con mayor abandono.</li>
    <li>La regresión logística y Random Forest muestran que <code>Contract</code>, <code>tenure</code> y <code>MonthlyCharges</code> son predictores clave.</li>
  </ul>



  <!-- Recomendaciones -->
  <h2>🔹 Recomendaciones</h2>
  <ul>
    <li>Diseñar campañas de retención enfocadas en clientes con contratos de mes a mes.</li>
    <li>Ofrecer incentivos para migrar a contratos de mayor permanencia (descuentos, servicios adicionales).</li>
    <li>Dar atención especial a clientes con altos cargos mensuales y poca antigüedad.</li>
    <li>Mejorar la experiencia de servicio en Internet y soporte técnico, ya que impacta en la decisión de abandonar.</li>
    <li>Implementar alertas tempranas con modelos predictivos y contactar proactivamente a clientes en riesgo.</li>
  </ul>

</body>
</html>
