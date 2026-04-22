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

### 3. ⚖️ Discount & Premium Reversal Score PRO (Piso/Techo)
`piso-techo.pine`

Este indicador cuantifica el desbalance entre precio, momentum y fundamentales para detectar zonas de **agotamiento de tendencia**, identificando posibles **pisos (oportunidad)** y **techos (riesgo)** mediante un sistema de scoring dinámico y adaptativo.

---

#### 🧠 Núcleo del Modelo

El score se construye a partir de tres pilares principales:

* **Reversión a la Media (Mean Reversion):**  
  Mide la desviación porcentual del precio respecto a su media móvil adaptativa (SMA dinámica según timeframe).

* **Momentum Asimétrico (30 días):**  
  Evalúa cuánto cayó el precio desde su máximo reciente vs cuánto subió desde su mínimo, detectando desequilibrios reales de presión compradora/vendedora.

* **Fundamentales (si disponibles):**  
  Integra métricas clave como:
  - P/E actual vs histórico (≈5 años)
  - ROA (Return on Assets)
  - ROIC (Return on Invested Capital)

  Esto permite diferenciar entre:
  - Caídas justificadas (trampas de valor)
  - Oportunidades reales (descuento genuino)

---

#### ⚙️ Normalización Inteligente

Todos los componentes son transformados mediante una función de **normalización no lineal (soft-clamping)** que:

* Evita que valores extremos dominen el modelo  
* Permite comparar activos con diferentes volatilidades  
* Hace el score más estable entre acciones, índices y crypto  

---

#### 📊 Régimen de Mercado (Pesos Dinámicos)

El indicador ajusta automáticamente la importancia de cada componente según el contexto:

* **Mercado lateral →** mayor peso a reversión a la media  
* **Mercado en tendencia →** mayor peso al momentum  

Esto se calcula mediante la pendiente relativa entre SMA 50 y SMA 200.

---

#### 🚨 Detector de Overextension (Clave)

Incorpora un modelo explícito de comportamiento de mercado:

* 🚀 **Rush alcista (parabólico)**  
  → Penalización por riesgo de burbuja / euforia  

* 🩸 **Rush bajista (capitulación)**  
  → Bonificación por oportunidad / pánico  

Basado en:
- Run-up desde mínimos (~6 meses)
- Drawdown desde máximos

---

#### 🔍 Confluencia Multi-Indicador

El score se amplifica o atenúa según señales técnicas en tiempo real:

* **RSI**
  - <30 → posible piso  
  - >70 → posible techo  

* **Bandas de Bollinger**
  - Ruptura de extremos (±2σ)

* **MACD**
  - Giro del histograma
  - Confirmación de cambio de momentum

* **Volumen (Z-score)**
  - Detecta clímax de capitulación o euforia institucional

* **VIX (Sentimiento Global)**
  - Alto → miedo (potencial oportunidad)
  - Bajo → complacencia (potencial riesgo)

---

#### 🌍 Filtro Macro (Contexto de Mercado)

Se incorpora un filtro basado en la **SMA 200**:

* Mercado alcista → señales completas  
* Mercado bajista → señales de compra penalizadas  

Esto evita sobreexposición en contextos macro adversos.

---

#### 🧮 Score Final

El resultado es un valor continuo acotado:

* **+100 a +200 → Descuento fuerte (pánico / oportunidad)**  
* **0 → Precio justo**  
* **-100 a -200 → Sobreprecio (euforia / riesgo)**  

---

#### 📊 Dashboard Visual

Panel en tiempo real que muestra:

* Precio promedio (SMA)
* P/E actual vs histórico (si aplica)
* ROIC / ROA
* Estado:
  - 🟢 `DISCOUNT BY X%`
  - 🔴 `OVERPRICED BY X%`

Adaptativo:
- Acciones → muestra fundamentales  
- Crypto/Forex → modo técnico puro  

---

#### 🧠 Autorregulación Adaptativa

El modelo se ajusta automáticamente según:

* Tipo de activo (con o sin fundamentales)
* Volatilidad implícita
* Régimen de mercado
* Comportamiento histórico (~5 años)

Esto reduce significativamente:
- Falsos positivos
- Sesgos por activos específicos
- Sobreajuste a condiciones pasadas

---

#### 🎯 Filosofía del Indicador

Este sistema está diseñado bajo una premisa clave:

> *El mercado castiga la euforia y recompensa el pánico.*

Por lo tanto:
- Subidas violentas → aumentan el riesgo esperado  
- Caídas agresivas → aumentan la probabilidad de reversión  

---

#### 🧪 Uso recomendado

* Swing trading / position trading  
* Identificación de zonas de entrada/salida  
* Confirmación de setups macro  
* Complemento para análisis fundamental  

---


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
