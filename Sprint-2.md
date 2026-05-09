# ⚡ SMARTWATT AI — Sprint 2
## Arquitectura, Integración e Inteligencia Artificial

---

# 📌 INTRODUCCIÓN

En este segundo sprint, el proyecto SmartWatt evoluciona desde la definición conceptual realizada en el Sprint 1 hacia una arquitectura más completa y estructurada.

El objetivo principal de esta fase es diseñar la infraestructura tecnológica necesaria para integrar las diferentes fuentes de información, implementar los primeros modelos de inteligencia artificial y definir la experiencia de usuario del sistema.

Durante este sprint se han abordado aspectos clave relacionados con la arquitectura software, los patrones de integración, los modelos predictivos, los prototipos visuales y la definición de los principales casos de uso del sistema.

---

# 🏗️ ARQUITECTURA GLOBAL DEL SISTEMA

La arquitectura de SmartWatt se basa en un modelo modular dividido en varias capas independientes que permiten separar responsabilidades y mejorar la escalabilidad del sistema.

## Componentes principales

### 📱 Frontend

Interfaz desarrollada para que el usuario pueda:

- Consultar el precio de la electricidad.
- Recibir recomendaciones inteligentes.
- Visualizar simulaciones de ahorro.
- Configurar alertas energéticas.

### ⚙️ Backend

Encargado de:

- Procesar las peticiones del usuario.
- Gestionar la lógica de negocio.
- Integrar APIs externas.
- Ejecutar recomendaciones energéticas.

### 🗄️ Base de Datos

Sistema de almacenamiento encargado de mantener:

- Histórico de precios energéticos.
- Datos meteorológicos.
- Perfil de consumo del usuario.
- Configuraciones personalizadas.

### 🤖 Módulo de Inteligencia Artificial

Responsable de:

- Analizar tendencias energéticas.
- Predecir precios futuros.
- Detectar patrones de consumo.
- Generar recomendaciones inteligentes.

### 🌐 APIs Externas

#### API ESIOS

Fuente oficial de precios de electricidad en España.

#### OpenWeather API

Servicio meteorológico utilizado para correlacionar clima y consumo energético.

---

# 🔌 INTEGRACIÓN DE COMPONENTES

El sistema utiliza un modelo de integración basado en APIs REST y procesamiento de datos en tiempo real.

## Estrategia de integración

- Comunicación mediante JSON.
- Arquitectura desacoplada.
- Separación entre frontend y backend.
- Integración modular de APIs externas.

## Flujo principal del sistema

1. El backend solicita datos energéticos a ESIOS.
2. Se obtienen datos climáticos desde OpenWeather.
3. Los datos son almacenados y procesados.
4. El módulo IA analiza la información.
5. El usuario recibe recomendaciones inteligentes.

---

# 🧠 IMPLEMENTACIÓN DE INTELIGENCIA ARTIFICIAL

SmartWatt incorpora un sistema de inteligencia artificial enfocado en la predicción energética y la recomendación personalizada.

## 📈 Predicción de precios

Se utilizarán modelos de series temporales para anticipar tendencias energéticas.

### Tecnologías previstas

- Scikit-learn
- Prophet
- TensorFlow (futuras mejoras)

## 💡 Sistema de recomendaciones

El sistema analiza:

- Horarios de consumo.
- Precio de la electricidad.
- Variables meteorológicas.
- Hábitos del usuario.

Con esta información, SmartWatt genera recomendaciones automáticas sobre el mejor momento para utilizar determinados electrodomésticos.

---

# 🖥️ MOCKUPS Y EXPERIENCIA DE USUARIO

Durante este sprint se han diseñado diferentes mockups centrados en la experiencia de usuario.

## Objetivos de la interfaz

- Diseño intuitivo.
- Visualización clara de precios.
- Navegación sencilla.
- Alertas visibles y accesibles.

## Funcionalidades representadas

- Dashboard energético.
- Simulación de ahorro.
- Configuración de alertas.
- Recomendaciones inteligentes.

---

# 📋 CASOS DE USO PRINCIPALES

## Caso de Uso 1 — Simulación de ahorro

El usuario introduce información sobre su consumo eléctrico y el sistema calcula cuánto dinero podría ahorrar siguiendo las recomendaciones propuestas.

## Caso de Uso 2 — Alerta de Hora Oro

El sistema detecta momentos de bajo coste energético y envía una notificación automática al usuario.

## Caso de Uso 3 — Recomendación inteligente

SmartWatt analiza el comportamiento del usuario y recomienda el mejor momento para utilizar determinados electrodomésticos.

---

# 🔒 SEGURIDAD Y GESTIÓN DE DATOS

Para garantizar la protección de la información:

- Las comunicaciones utilizarán HTTPS.
- Las APIs requerirán autenticación.
- Los datos personales serán tratados siguiendo principios básicos de seguridad.

Además, el sistema mantendrá una estructura desacoplada para reducir riesgos y mejorar el mantenimiento.

---

# 📊 TECNOLOGÍAS UTILIZADAS

| Componente | Tecnología |
|---|---|
| Backend | Python |
| Frontend | React / Flutter |
| Inteligencia Artificial | Scikit-learn / Prophet |
| Base de Datos | MySQL |
| APIs externas | ESIOS / OpenWeather |
| Comunicación | REST + JSON |

---

# 🚀 RESULTADOS DEL SPRINT 2

Durante este sprint se han conseguido los siguientes avances:

- Diseño de la arquitectura global.
- Definición del modelo de integración.
- Diseño inicial del sistema IA.
- Desarrollo de casos de uso.
- Creación de mockups de interfaz.
- Definición de tecnologías y componentes.

---

# 🔮 PRÓXIMOS PASOS

En los siguientes sprints se continuará con:

- Desarrollo funcional del backend.
- Entrenamiento de modelos predictivos.
- Integración completa de APIs.
- Implementación del sistema de alertas.
- Desarrollo del frontend interactivo.
- Despliegue inicial del sistema.

---

# ✅ CONCLUSIÓN

El Sprint 2 ha permitido transformar SmartWatt desde una idea conceptual hacia una solución tecnológica estructurada y escalable.

La definición de la arquitectura, los componentes de integración y la estrategia de inteligencia artificial establecen una base sólida para el desarrollo futuro del proyecto.

SmartWatt busca convertirse en una plataforma capaz de combinar ahorro energético, automatización e inteligencia artificial para mejorar la experiencia del usuario y optimizar el consumo eléctrico doméstico.