<div align="center">

<img src="assets/profile-banner.svg" alt="Cristian — Estadística e Informática, audio, IA local, web y ciberseguridad" width="100%" />

**Estadística e Informática** · Audio · IA local · Web · Ciberseguridad

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![PySide6](https://img.shields.io/badge/PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white)](https://doc.qt.io/qtforpython-6/)
[![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=111827)](https://www.linux.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-149ECA?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://www.r-project.org/)

[![Portafolio](https://img.shields.io/badge/Portafolio-7C3AED?style=for-the-badge&logo=vercel&logoColor=white)](https://cristian-portfolio-lilac.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-Cristian--code24-111827?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cristian-code24)

</div>

![Separador de color](assets/section-divider.svg)

## Proyecto principal · Asla Group Perú

[![Vista previa de Asla Group Perú](assets/asla-group-preview.png)](https://aslagroupperu.com)

<details>
<summary>Detalles y sitio oficial</summary>

Vista previa gráfica ilustrativa; no es una captura del sitio.

**Sitio:** [aslagroupperu.com](https://aslagroupperu.com)

</details>

![Separador de color](assets/section-divider.svg)

## Sobre mí

Me interesa conectar **estadística e informática** para crear herramientas
prácticas: aplicaciones de audio, IA que se ejecuta localmente, experiencias
web interactivas y proyectos de ciberseguridad. Trabajo principalmente con
Python, interfaces Qt y tecnologías web.

## Stack observado en mis proyectos

| Área | Herramientas |
| --- | --- |
| Estadística y análisis | Python, NumPy, R, Shiny |
| IA local | PyTorch, MLP, entrenamiento en CPU |
| Audio y escritorio | PySide6, Qt/QPainter, RMS/dBFS, PulseAudio/PipeWire |
| Web | TypeScript, React, Next.js, Streamlit |
| Linux y rendimiento | Deepin/Debian, C++ opcional para RMS |
| Calidad | `unittest`, pruebas de lógica, persistencia y UI |

![Separador de color](assets/section-divider.svg)

## Proyecto técnico · Radio Voz

[![Radio Voz — Cabina Mixxx, RMS/dBFS y Lab NN con PyTorch](assets/radiovoz-card.svg)](https://github.com/Cristian-code24/radiovoz)

**Radio Voz** combina una herramienta auxiliar de cabina para Mixxx con un
laboratorio neuronal local e independiente. La cabina observa el nivel RMS de
salida en dBFS; el Lab NN registra simulaciones y feedback, entrena un MLP en
PyTorch y presenta la red con Qt/QPainter. El laboratorio no reproduce audio ni
controla la transmisión.

### Arquitectura

```mermaid
flowchart LR
    M[Mixxx] -->|Salida .monitor| MON[PulseAudio / PipeWire-Pulse]
    MON --> RMS[RMS y nivel dBFS]
    RMS --> CAB[Cabina PySide6]
    CAB --> STORE[session_stats.jsonl]
    STORE --> SID[session_id persistente]
    STORE --> STATS[Panel Estadísticas]

    LAB[Simulador Lab NN] --> EVENTS[events.jsonl]
    EVENTS --> TRAIN[Entrenamiento MLP · PyTorch CPU]
    TRAIN --> MODEL[nn_bandit.pt]
    EVENTS --> VIEW[Vista en vivo · QPainter]
    MODEL --> LAB
    VIEW --> STATS
```

La actividad de cabina y la del laboratorio se guardan por separado. El botón
**Nueva sesión / Limpiar vista** crea un nuevo ID de sesión y cambia el corte
visual sin borrar el historial ni el modelo del laboratorio. El proyecto
incluye una suite de pruebas automatizadas con `unittest`.

![Separador de color](assets/section-divider.svg)

## Otros proyectos

| Proyecto | Área / stack verificado |
| --- | --- |
| [Expológica](https://github.com/Cristian-code24/expologica) | Presentación web de lógica booleana · Python, Streamlit |
| [ICE-CLUB](https://github.com/Cristian-code24/ICE-CLUB) | Aplicación web · TypeScript, Next.js, React |
| [NVIDIA AI Growth Modeler](https://github.com/Cristian-code24/NVIDIA-AI-GROWTH-MODELER) | Modelo interactivo · R, Shiny |
| [NEX-PULSE-Agent](https://github.com/Cristian-code24/NEX-PULSE-Agent) | Repositorio de software |
| [modelos-matematico](https://github.com/Cristian-code24/modelos-matematico) | Repositorio de matemáticas |
| [probador-de-contrase-as](https://github.com/Cristian-code24/probador-de-contrase-as) | Repositorio web |
| [tarea-calculo3](https://github.com/Cristian-code24/tarea-calculo3) | Repositorio de cálculo |

[![Expológica — Lógica booleana interactiva con Streamlit](assets/expologica-card.svg)](https://github.com/Cristian-code24/expologica)

## Enlaces

- **Portafolio:** [cristian-portfolio-lilac.vercel.app](https://cristian-portfolio-lilac.vercel.app)
- **GitHub:** [@Cristian-code24](https://github.com/Cristian-code24)

<details>
<summary>English</summary>

I connect **Statistics and Computer Science** to build practical tools for
local audio, on-device AI, interactive web experiences, and cybersecurity.
My featured project, [Radio Voz](https://github.com/Cristian-code24/radiovoz),
combines Mixxx output-level monitoring in dBFS with a separate PyTorch neural
lab, persistent event history, and a Qt/QPainter live view.

</details>
