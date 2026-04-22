# 💹 Pine Scripts Collection - TradingView

![Pine Script](https://img.shields.io/badge/Pine_Script-v6.0-29b6f6?style=for-the-badge&logo=tradingview&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Author](https://img.shields.io/badge/Author-martdumo-orange?style=for-the-badge&logo=github)
![Status](https://img.shields.io/badge/Status-Production--Ready-blue?style=for-the-badge)

Colección de indicadores avanzados desarrollados en **Pine Script v6** para la plataforma TradingView. Estas herramientas están diseñadas para el análisis técnico y fundamental, enfocándose en la estacionalidad del mercado y la detección de extremos de valoración (euforia/miedo).

---

## 📑 Índice de Herramientas
1. [📅 Analizador de Estacionalidad](#1-analizador-de-estacionalidad-3-tablas-independientes)
2. [🧠 Value Score Pro: Euforia/Miedo](#2-value-score-pro-euforiamiedo)
3. [⚖️ Discount & Premium Reversal Score (Piso/Techo)](#3-discount--premium-reversal-score-piso-techo)

---

## 🛠️ Herramientas Incluidas

### 1. 📅 Analizador de Estacionalidad (3 Tablas Independientes)
`estacionalidad.pine`

Este indicador proporciona una visión multidimensional de los ciclos del mercado mediante tres tablas estadísticas configurables:

*   **Tabla de Días (Izquierda):** Muestra la variación porcentual respecto al máximo de los últimos 30 días, filtrado específicamente para los últimos 5 años. Incluye un desplazamiento visual configurable para ajustar la sensibilidad.
*   **Tabla de Meses (Centro):** Calcula el retorno promedio mensual histórico de todo el dataset disponible para el activo.
*   **Tabla de Semanas (Derecha):** Desglosa el rendimiento promedio por cada una de las 53 semanas del año.
*   **Estética Dark Mode:** Interfaz optimizada para temas oscuros con una paleta de colores distintiva (Azul para retornos positivos, Verde para negativos).

### 2. 🧠 Value Score Pro: Euforia/Miedo
`euforia-miedo.pine`

Un oscilador de sentimiento y valoración basado en los principios de inversión de **Warren Buffett & Charlie Munger**. Combina datos fundamentales y métricas de volatilidad:

*   **Métricas de Calidad:** Evalúa EPS, ROE, P/E Ratio y PEG (Price/Earnings-to-Growth).
*   **Filtro VIX Relativo:** Incorpora el índice de volatilidad para normalizar el sentimiento de miedo en el mercado.
*   **Detector de Burbujas/Pánico:** Algoritmo dinámico que penaliza subidas parabólicas insostenibles y detecta oportunidades en caídas extremas (drawdowns).
*   **Score Final (-100 a 100):** 
    *   **Zonas de Compra (Verde > 75):** Indica miedo extremo o infravaloración.
    *   **Zonas de Riesgo (Rojo < -75):** Indica euforia o sobrevaloración extrema.
*   **Historial Mensual:** Incluye una tabla con el cierre de los scores de los últimos 12 meses para seguimiento de tendencia macro.

### 3. ⚖️ Discount & Premium Reversal Score (Piso/Techo)
`piso-techo.pine`

Este indicador identifica puntos de agotamiento de tendencia y posibles reversiones mediante un sistema de puntuación que normaliza el precio actual frente a su comportamiento histórico de 5 años:

*   **Detección de Piso/Techo:** Calcula la posición del precio respecto a los máximos y mínimos de los últimos 30 días, ajustando el resultado según la volatilidad histórica de largo plazo (lookback de 1260 días).
*   **Confluencia Multi-Indicador:** El score base se potencia mediante filtros de confirmación en tiempo real:
    *   **RSI:** Detecta niveles críticos de sobrecompra o sobreventa.
    *   **Bandas de Bollinger:** Identifica rupturas de los extremos de volatilidad (2 desviaciones estándar).
    *   **MACD:** Analiza giros en el histograma y líneas de señal para confirmar el agotamiento del momentum.
    *   **Volumen:** Filtra clímax de capitulación o euforia institucional mediante una SMA de 20 periodos.
    *   **VIX (Sentimiento Global):** Ajusta la puntuación según el miedo o complacencia del mercado general (S&P 500).
*   **Dashboard Visual:** Muestra un estado dinámico en la esquina superior derecha ("DISCOUNT" para suelos o "PREMIUM" para techos) con un porcentaje de fuerza de la señal.
*   **Autorregulación:** Algoritmo inteligente que aprende de los últimos 5 años de datos para evitar señales falsas en activos con diferentes perfiles de riesgo.

---

## 🚀 Instalación y Uso

1. Abre TradingView y entra en el **Pine Editor**.
2. Crea un nuevo **Indicator**.
3. Copia y pega el contenido del archivo `.pine` deseado.
4. Haz clic en **Save** y luego en **Add to Chart**.
5. *Nota: Se recomienda usar el timeframe diario (D) para una precisión óptima en todos los indicadores.*

---

## 👨‍💻 Autor

**Martin Alfredo Dumont**  
[![GitHub](https://img.shields.io/badge/GitHub-martdumo-181717?style=flat&logo=github)](https://github.com/martdumo)  
Desarrollado con pasión por el análisis de datos y los mercados financieros.

---

## ⚠️ Descargo de Responsabilidad (Disclaimer)

**ESTO NO ES UN CONSEJO DE INVERSIÓN.**

El contenido de este repositorio y los indicadores proporcionados son únicamente para fines educativos y de investigación. El trading de activos financieros conlleva un riesgo significativo de pérdida. El autor no se hace responsable de las decisiones financieras tomadas basadas en el uso de estos scripts. Siempre realice su propio análisis y consulte con un asesor financiero certificado antes de invertir.

---

## 📜 Licencia

Este proyecto está bajo la Licencia **MIT**.

---
<p align="center">
  Hecho con ❤️ por martdumo
</p>
