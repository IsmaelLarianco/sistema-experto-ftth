# Diagnóstico de fallas FTTH/GPON (sistema experto)

Sistema experto en **Python** que, a partir de síntomas de una red de fibra óptica
(potencia Rx en ONT/OLT, alarmas LOS, Dying Gasp, BER, alcance de la falla y contexto),
deduce la **causa más probable** y sugiere las acciones de campo en orden.

- **Motor:** encadenamiento hacia adelante con reglas SI-ENTONCES.
- **Incertidumbre:** factores de certeza estilo MYCIN (`CF = CF1 + CF2 · (1 − CF1)`).
- **Explicabilidad:** cada diagnóstico muestra las reglas que lo respaldan.
- **Despliegue:** interfaz HTML estática + función serverless de Python en Vercel.
- **Dependencias:** ninguna (solo librería estándar).

