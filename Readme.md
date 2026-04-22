# 💹 Pine Scripts Collection - TradingView

![Pine Script](https://img.shields.io/badge/Pine_Script-v6.0-29b6f6?style=for-the-badge&logo=tradingview&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Author](https://img.shields.io/badge/Author-martdumo-orange?style=for-the-badge&logo=github)
![Status](https://img.shields.io/badge/Status-Production--Ready-blue?style=for-the-badge)

Colección de indicadores avanzados desarrollados en **Pine Script v6** para la plataforma TradingView. Estas herramientas están diseñadas para el análisis técnico y fundamental, enfocándose en la estacionalidad del mercado y la detección de extremos de valoración (euforia/miedo).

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

---

## 🚀 Instalación y Uso

1. Abre TradingView y entra en el **Pine Editor**.
2. Crea un nuevo **Indicator**.
3. Copia y pega el contenido del archivo `.pine` deseado.
4. Haz clic en **Save** y luego en **Add to Chart**.
5. *Nota: Se recomienda usar el timeframe diario (D) para una precisión óptima en ambos indicadores.*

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
