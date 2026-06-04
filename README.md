# 🤖 Agente Organizacional ORION — EP2

**Asignatura:** Taller de Inteligencia Artificial en la Empresa  
**Evaluación:** Evaluación Parcial 2  
**Framework:** LangChain 1.x + LangGraph + Google Gemini  

---

## 📋 Descripción

ORION es un agente funcional basado en el patrón **ReAct (Reasoning + Acting)** que automatiza tareas de gestión de proyectos en un contexto organizacional simulado. El agente integra herramientas de **consulta**, **escritura** y **razonamiento**, junto con un sistema de **memoria de dos niveles** (corto y largo plazo).

### Indicadores de Logro cubiertos

| Indicador | Descripción |
|---|---|
| IL2.1 | 6 herramientas de consulta, escritura y razonamiento |
| IL2.2 | Memoria de corto plazo (buffer k=5) y largo plazo (búsqueda por keywords) |
| IL2.3 | Agente ReAct con planificación multietapa y comportamiento adaptativo |
| IL2.4 | Diagrama de orquestación y documentación técnica completa |

---

## 🏗️ Arquitectura

```
[USUARIO] ──► ejecutar_orion(consulta)
                       │
          ┌────────────▼────────────────────────┐
          │  Recuperar contexto LP              │
          │  Cargar historial CP (k=5)          │
          └────────────┬────────────────────────┘
                       │
          ┌────────────▼────────────────────────┐
          │   AGENTE ReAct — LangGraph           │
          │   Gemini Flash + 6 herramientas      │
          │   Thought → Action → Observation    │
          └──────┬──────────────────────┬────────┘
                 │                      │
  ┌──────────────▼──────┐  ┌───────────▼──────────────────┐
  │   HERRAMIENTAS       │  │   MEMORIA                    │
  │ consultar_proy.     │  │  CP: Buffer k=5 (sesión)     │
  │ buscar_empleado     │  │  LP: Búsqueda por keywords   │
  │ redactar_reporte    │  └──────────────────────────────┘
  │ crear_acta          │
  │ calcular_prior.     │  ┌──────────────────────────────┐
  │ evaluar_riesgo      │  │   BASE DE DATOS              │
  └─────────────────────┘  │   PROYECTOS_DB / EMPLEADOS   │
                            └──────────────────────────────┘
          │
          ▼
  Guardar CP + LP ──► [RESPUESTA AL USUARIO]
```

---

## ⚙️ Requisitos

- Cuenta de Google (para la API Key de Gemini)
- Google Colab (recomendado) o Python 3.10+
- API Key gratuita de Google AI Studio

---

## 🚀 Instrucciones de ejecución

### Opción 1: Google Colab (recomendado)

1. Abre [Google Colab](https://colab.research.google.com)
2. Sube el archivo `EP2_Agente_ORION_Gemini.ipynb`
3. Ejecuta la **Celda 1** (instalación de dependencias)
4. Ve a **Entorno de ejecución → Reiniciar sesión**
5. Ejecuta todas las celdas desde la **Celda 2** en adelante en orden
6. En la **Celda 3** ingresa tu API Key de Google Gemini

### Obtener API Key gratuita de Google Gemini

1. Ve a [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Inicia sesión con tu cuenta de Gmail
3. Haz clic en **"Create API Key"**
4. Copia la clave generada (formato: `AIza...`)
5. Pégala cuando el notebook la solicite

### Opción 2: Ejecución local

```bash
# Instalar dependencias
pip install langchain langchain-google-genai langgraph google-generativeai

# Configurar API Key
export GOOGLE_API_KEY="tu_api_key_aqui"

# Ejecutar el notebook con Jupyter
jupyter notebook EP2_Agente_ORION_Gemini.ipynb
```

---

## 🗂️ Estructura del repositorio

```
├── EP2_Agente_ORION_Gemini.ipynb   # Notebook principal (Google Colab)
├── README.md                        # Este archivo
└── Informe_EP2_Agente_ORION.docx   # Informe técnico (máx. 5 páginas)
```

---

## 🧪 Pruebas incluidas

| Prueba | Descripción | Indicador |
|---|---|---|
| Prueba 1 | Consulta de proyectos atrasados | IL2.1 |
| Prueba 2 | Análisis de prioridad y riesgo de equipo | IL2.3 |
| Prueba 3 | Tarea multietapa: prioridad + reporte + acta | IL2.3 |
| Prueba 4 | Recuperación de contexto histórico (memoria LP) | IL2.2 |

---

## 🔧 Herramientas del agente

| Categoría | Herramienta | Función |
|---|---|---|
| Consulta | `consultar_proyectos` | Estado, avance y equipo de proyectos |
| Consulta | `buscar_empleado` | Rol, carga y habilidades del empleado |
| Escritura | `redactar_reporte` | Reporte formal de estado con recomendaciones |
| Escritura | `crear_acta` | Plantilla de acta de reunión estructurada |
| Razonamiento | `calcular_prioridad` | Score de prioridad 1-10 con factores explicados |
| Razonamiento | `evaluar_riesgo_equipo` | Nivel de sobrecarga y riesgo de burnout |

---

## 📚 Referencias

- Chase, H. (2022). *LangChain* [Software]. https://github.com/langchain-ai/langchain
- Google. (2024). *Gemini API documentation*. https://ai.google.dev/docs
- LangChain. (2024). *LangGraph documentation*. https://langchain-ai.github.io/langgraph/
- Yao, S. et al. (2023). ReAct: Synergizing reasoning and acting in language models. *ICLR 2023*. https://arxiv.org/abs/2210.03629
