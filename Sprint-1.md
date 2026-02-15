# MOTIVACIÓN

Nuestra motivación para realizar este proyecto es la volatilidiad energética en España, ya que el consumidor doméstico se encuentra en una situación de indefensión. El sistema por el cual sufrimos la tarificación por horas ha transformado el acto cotidiano de encender un electrodoméstico en una decisión financiera.

**¿Por qué nace SmartWatt?**
Nace por trés razones principales:
* La interpretación de la información: Existe una gran cantidad de datos abiertos (Open Data) de Red Eléctrica (ESIOS) y servicios meteorológicos, pero están fragmentados y son difíciles de interpretar para el ciudadano medio.
* Falta de Proactividad: Las apps actuales son reactivas (muestran lo que ya gastaste). Nuestro proyecto busca ser proactivo: utiliza la IA para anticiparse al mercado y al clima.
* Sostenibilidad y Ahorro: No solo buscamos reducir la factura en un 20-30%, sino también desplazar el consumo a horas donde la energía es más limpia (mayor peso de renovables en la red), alineando el ahorro personal con el beneficio medioambiental.

# OBJETIVOS Y SUBOBJETIVOS DEL PROYECTO

Nuestro objetivo es desarrollar una plataforma inteligente de gestión energética que integre datos en tiempo real de mercados eléctricos y previsiones meteorológicas para ofrecer recomendaciones personalizadas de consumo, optimizando el gasto del hogar mediante modelos predictivos de Inteligencia Artificial.

Para ello queremos cumplir con tres objetivos principales:

**Objetivo Nº1: Integración de Fuentes de Datos y Arquitectura (Sistemas)**
* Implementar un módulo de conexión con la API de ESIOS para la ingesta automatizada del Precio Voluntario para el Pequeño Consumidor (PVPC) cada 24 horas.

* Integrar la API de OpenWeather para correlacionar el consumo previsto con variables climáticas (nubosidad para placas solares o temperatura para calefacción).

* Diseñar un modelo de datos en MySQL que almacene el histórico de precios y el perfil de uso simulado del usuario.

**Objetivo Nº2: Inteligencia de Negocio y Modelado Predictivo (IA)**

* Desarrollar un modelo de Series Temporales (usando librerías como Scikit-learn o Prophet) para predecir tendencias de precios antes de su publicación oficial.

* Crear un algoritmo de recomendación que identifique las "Ventanas de Oportunidad" diarias basándose en el cruce de precio bajo y condiciones climáticas óptimas.

* Implementar una lógica de Simulación de Ahorro que cuantifique el beneficio económico real de seguir las sugerencias del asistente.

**Objetivo Nº3: Interacción y Valor de Usuario (Producto)**

* Diseñar una interfaz intuitiva (Dashboard) que visualice de forma clara los periodos de luz "Caro", "Medio" y "Barato".

* Configurar un sistema de alertas proactivas (Notificaciones Push) que avise al usuario en los momentos de precio mínimo (Hora Oro).

* Evaluar la viabilidad del modelo de negocio mediante el análisis del TAM-SAM (mercado de hogares con tarifa regulada en España).