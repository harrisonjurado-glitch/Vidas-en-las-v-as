# 🦈 Vidas-en-las-v-as · Data Tank Medellín

**Encargo:** Vías  
**Equipo:** [@harrisonjurado-glitch]  
**Taller:** Data Tank · EstudIA · Universidad EAFIT · 5 de diciembre de 2026

## ❓ La pregunta
¿Qué tan probable es que un incidente de tránsito en Medellín termine con personas fallecidas según la clase de incidente, la hora y el tipo de lugar?

## 💡 El hallazgo
Un **atropello tiene 5,7 veces más probabilidad** de terminar con muertos que un choque (2,30 % frente a 0,40 %), y al ocurrir en horario nocturno sobre un tramo de vía (22:00 h) su probabilidad estimada de letalidad sube a **1,71 %**, casi **5 veces más** que un choque diurno en intersección (0,35 %).

![Letalidad por clase de incidente](modelo/[nombre-del-grafico].png)

## 🤖 El modelo
- **Ruta:** 🌿 Brote (Python)
- **Qué predice:** La probabilidad estimada de que un incidente de tránsito registre al menos una persona fallecida (`hubo_muertos = SI`).
- **Con qué pistas:** `clase_incidente`, `hora` y `lugar` (excluyendo `gravedad` para evitar fuga de datos).
- **Qué tan bien funciona:** Su **ROC-AUC es de 0,772** en el conjunto de prueba (20 % estratificado sobre 45.795 registros de 2019), logrando distinguir adecuadamente los escenarios de mayor riesgo relativo pese al fuerte desbalance de clases (solo 0,51 % de incidentes fatales).
- **Archivos:** [Enlace al notebook en `modelo/modelo_vias.ipynb`]

## ✅ IA y verificación
- **Lo que hizo la IA:** Exploró las 11 columnas del dataset, calculó las tasas de letalidad por clase de incidente, estructuró el pipeline de regresión logística en Python (`scikit-learn`) y ayudó a interpretar las probabilidades y las limitaciones estadísticas del archivo.
- **Lo que verificamos nosotros:** Ejecutamos el código en Python directamente sobre los 45.795 registros de 2019, confirmando el total de 234 incidentes con muertos (0,51 %), las tasas por clase (Atropello: 97/4.221 = 2,30 %; Choque: 124/30.766 = 0,40 %), el riesgo de muestras pequeñas como `Incendio` (10 casos, 1 fatal) y las predicciones del modelo (1,71 % vs. 0,35 %).

## 📣 Nuestra recomendación
Priorizar la **infraestructura peatonal segura, la iluminación y el control de velocidad en tramos de vía durante horario nocturno**, donde los atropellos multiplican el riesgo de fatalidad. Al mismo tiempo, mantener medidas de prevención en **choques**, ya que aunque tienen una tasa de letalidad menor, concentran el mayor volumen absoluto de muertes (124 de los 234 casos fatales en 2019).

## 🧠 Lo que aprendimos
[Una o dos frases.]

---
**Datos:** ver [`datos/README.md`](datos/README.md) para las fuentes y licencias.
