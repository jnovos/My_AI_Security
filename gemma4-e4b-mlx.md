# 📄 Reporte de Análisis de Código: Vevor_ESP32_BLE_3VIC.ino

## 🤖 Metadatos del Informe
| Atributo | Valor |
| :--- | :--- |
| **Modelo LLM** | Gemma 4-e4b-mlx |
| **Sistema Operativo de Ejecución** | Unix-like (Darwin/Code Mode) |
| **Lenguaje de Código** | C++ (Arduino Sketch) |
| **Plataforma Target** | ESP32 Microcontroller |
| **Fecha de Generación** | 02 de Diciembre de 2026 |

---

## 📝 Resumen Ejecutivo
El archivo `Vevor_ESP32_BLE_3VIC.ino` funciona como un **Gateway de Control y Monitoreo** avanzado, diseñado para ser ejecutado en un microcontrolador ESP32. Su función principal es unificar la gestión de sistemas de energía *off-grid* (incluyendo la monitorización de la batería y el solar) y el control de sistemas de climatización (calefacción Vevor).

El dispositivo utiliza **Bluetooth Low Energy (BLE)** para interactuar con periféricos y **Wi-Fi** para exponer una **interfaz web** completa que permite la visualización de datos en tiempo real y la ejecución de comandos remotos.

## ⚙️ Funcionalidades Técnicas Detalladas

### 🌬️ Control de Calefacción Vevor
Esta sección maneja la lógica de la calefacción, que opera a través de comandos BLE.

*   **Comandos:** Permite al usuario enviar comandos específicos (`CMD_POWER`, `CMD_LEVEL_OR_TEMP`) para controlar el estado (ON/OFF) y la potencia de la unidad.
*   **Interfaz de Control:** La interfaz web incluye un sistema de botones para:
    *   Encender y apagar.
    *   Ajustar el **Nivel de Potencia** (con botones `+` y `-` para incremento/decremento).
    *   Fijar la **Temperatura Objetivo** (estableciendo un rango entre 8°C y 36°C).
*   **Monitoreo:** Muestra indicadores vitales como la temperatura ambiente, la temperatura del intercambiador y cualquier código de error detectado por el sensor.

### 🔋 Monitoreo de Energía Victron
Esta es la funcionalidad más crítica y compleja. El código se encarga de la comunicación con tres dispositivos Victron (SmartSolar, SmartBattery, Blue Smart) a través de BLE.

*   **Seguridad de Datos:** Los datos de estos dispositivos vienen **cifrados**. El código implementa una rutina de descifrado **AES-CTR** utilizando la librería `mbedtls`, una tarea que requiere la validación de una cabecera y el *Nonce* específicos de Victron.
*   **Parseo de Datos:** Una vez descifrados, los *bytes* binarios se interpretan para extraer métricas críticas:
    *   **Voltaje y Corriente de Batería:** Lecturas en milivoltios (mV) y miliamperios (mA).
    *   **Producción de Energía:** Potencia solar (`PV_Power`) y consumo de carga (`Load_Current`).
    *   **Estado del Cargador:** Determina fases como "Bulk", "Absorción" o "Flotación".
    *   **Cálculo de Autonomía:** Se calcula el tiempo estimado de autonomía del sistema.
*   **Alertas:** El sistema monitorea continuamente la salud del sistema de energía y activa una alerta si el voltaje de la batería está por debajo de un umbral crítico (ej. 11.8V).

### 🖥️ Servidor Web y API (Interfaz de Usuario)
El microcontrolador expone una API en JSON y una interfaz gráfica en HTML para la interacción remota.

*   **`/api/data`:** Este *endpoint* es el corazón del sistema, donde se recolectan y procesan todos los datos del sistema (Vevor y Victron) antes de empaquetarlos en un objeto JSON.
*   **Renderizado:** La página web utiliza JavaScript para realizar *polling* (`setInterval(updateData, 3000)`) al *endpoint* `/api/data`, actualizando dinámicamente todos los indicadores sin necesidad de recargar la página.
*   **Respuesta:** La interfaz incluye un área de `alert-box` que se activa automáticamente si se detecta una anomalía en el sistema de energía.

### 🔄 Funcionalidades Avanzadas
*   **Actualización OTA:** El *sketch* integra `ElegantOTA`, permitiendo la actualización del firmware del ESP32 a través de la conexión Wi-Fi, lo que es fundamental para el mantenimiento de dispositivos *off-grid*.
*   **Integridad de Comandos:** Se implementa una función de **checksum** para validar la integridad de los comandos enviados a los dispositivos, previniendo errores de comunicación.
*   **Mantenimiento de Tareas:** Utiliza `vTaskDelete` y `xTaskCreatePinnedToCore` para manejar el *polling* de BLE en una tarea dedicada, lo que es crucial para el rendimiento del sistema embebido.

## 📈 Conclusión
Este proyecto representa una solución integral de **monitorización y control domótico** para entornos móviles o remotos. La complejidad se centra en la **ingeniería de protocolos** (descifrado AES y *parsing* de datos binarios) y la **resiliencia del sistema** (manejo de conexiones Wi-Fi/BLE y actualización OTA).
