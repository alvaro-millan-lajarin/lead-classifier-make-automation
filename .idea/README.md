# 🤖 AI Lead Classifier — Google Forms + Make + OpenAI + Google Sheets

Automatización que clasifica leads automáticamente usando IA en cuanto rellenan un formulario. Sin intervención manual, sin perder tiempo con leads fríos.

---

## ¿Qué hace?

1. Un lead rellena un **Google Form** con su nombre, email y mensaje
2. **Make.com** detecta la nueva respuesta
3. **OpenAI (GPT)** analiza el mensaje y devuelve una clasificación
4. El resultado se guarda automáticamente en **Google Sheets**

Todo en menos de 15 minutos desde que el lead envía el formulario.

---

## Demo

### Flujo en Make.com
```
[Google Forms] ──► [OpenAI GPT] ──► [JSON Parser] ──► [Google Sheets]
  Watch Responses   Generate completion   Parse JSON      Add a Row
```

### Resultado en Google Sheets

| Fecha | Nombre | Email | Mensaje | Clasificación | Puntuación | Motivo |
|-------|--------|-------|---------|---------------|------------|--------|
| 2026-05-24 | Álvaro | alvaro@gmail.com | Quiero info... | CALIENTE | 9 | Muy interesado, pide precio |
| 2026-05-24 | Ana | ana@gmail.com | Solo curiosidad | FRÍO | 2 | Sin intención de compra clara |

---

## Stack

| Herramienta | Uso |
|---|---|
| [Make.com](https://make.com) | Automatización del flujo |
| [OpenAI GPT](https://openai.com) | Análisis y clasificación del lead |
| Google Forms | Captura de leads |
| Google Sheets | Base de datos de resultados |

---

## Cómo replicarlo

### 1. Crea el Google Form con estos campos:
- Nombre completo
- Correo electrónico
- Mensaje / comentarios

### 2. Crea el Google Sheet con estas columnas:
```
A: Fecha | B: Nombre | C: Email | D: Mensaje | E: Clasificación | F: Puntuación | G: Motivo
```

### 3. Configura el escenario en Make.com

**Módulo 1 — Google Forms: Watch Responses**
- Conecta tu cuenta de Google
- Selecciona tu formulario

**Módulo 2 — OpenAI: Generate a Completion**
- Model: `gpt-4o-mini` (suficiente y económico)
- Prompt (copia exactamente esto):

```
Eres un asistente de ventas. Analiza este mensaje de un potencial cliente.

Responde ÚNICAMENTE con un objeto JSON en una sola línea, sin markdown,
sin backticks, sin texto adicional, empezando directamente con { y terminando con }.

Ejemplo exacto de formato:
{"clasificacion":"CALIENTE","puntuacion":8,"motivo":"Cliente muy interesado"}

clasificacion debe ser exactamente: CALIENTE, TIBIO o FRÍO
puntuacion debe ser un número del 1 al 10
motivo debe ser una frase corta

Mensaje del lead: {{1.answers}}
```

**Módulo 3 — JSON: Parse JSON**
- JSON string: `2. Result` (output de OpenAI)
- Data structure: dejar que Make lo detecte automáticamente tras el primer Run

**Módulo 4 — Google Sheets: Add a Row**
- Mapear cada columna con su campo correspondiente:
    - Fecha → `Last Submitted Time`
    - Nombre → `Answers: Nombre completo`
    - Email → `Answers: Correo electrónico`
    - Mensaje → `Answers: Mensaje`
    - Clasificación → `clasificacion` (del JSON parser)
    - Puntuación → `puntuacion` (del JSON parser)
    - Motivo → `motivo` (del JSON parser)

### 4. Activa el escenario
- Pulsa el toggle **"Every 15 minutes"** para que corra automáticamente

---

## Lógica de clasificación

| Clasificación | Puntuación | Perfil típico |
|---|---|---|
| 🔴 CALIENTE | 8 - 10 | Pide precio, fecha, quiere empezar ya |
| 🟡 TIBIO | 4 - 7 | Interesado pero sin urgencia clara |
| 🔵 FRÍO | 1 - 3 | Curiosidad general, sin intención de compra |

---

## Coste estimado

- **Make.com Free**: hasta 1.000 operaciones/mes (≈ 250 leads)
- **OpenAI GPT-4o-mini**: ~$0.001 por lead (prácticamente gratis)
- **Google Forms + Sheets**: gratuito

---

## Posibles mejoras

- [ ] Enviar email automático al lead según clasificación
- [ ] Notificación en Slack/Teams cuando llega un lead CALIENTE
- [ ] Dashboard en Google Sheets con gráficos de clasificación
- [ ] Añadir más campos al formulario (presupuesto, empresa, etc.)

---

## Autor

Hecho con Make.com + OpenAI. Sin código. 100% no-code.