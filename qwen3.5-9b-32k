# Informe de Análisis: Vevor_ESP32_BLE_3VIC.ino

## 📋 Resumen Ejecutivo

Este es un sketch de **Arduino/ESP32** que funciona como un **panel de control central** para un sistema de calefacción Vevor en una camper van AJAX, integrando también la monitorización de dispositivos Victron (SmartSolar, Smart Battery y Cargador Blue Smart).

---

## 🔧 Dispositivo Principal: Calefactor Vevor ESP32

El ESP32 se conecta vía **Bluetooth** al calentador Vevor y puede:

### Funcionalidades de Control

| Función | Descripción |
|---------|-------------|
| **Encender/Apagar** | Control remoto del calefactor ON/OFF |
| **Nivel de Potencia** | Ajuste L-1 a L-10 (10 niveles) |
| **Modo Termostato** | Fijar temperatura objetivo (8-36°C) |

### Monitoreo en Tiempo Real

El sistema obtiene los siguientes datos:

| Parámetro | Descripción |
|-----------|-------------|
| Estado actual | Standby / Precalentamiento / Ignición / Calefacción Activa / Enfriamiento |
| Temperatura ambiente | °C del entorno |
| Temperatura consigna | Temperatura objetivo del termostato |
| Nivel de potencia | L-1 a L-10 actual |
| Intercambiador (Body) | Temperatura de retorno en grados |
| Voltaje batería | 12V de la electrónica |
| Altitud | Lectura del sensor barométrico (m) |
| Código error | Detalle de fallo si existe (E-XXX) |

---

## 🔋 Monitoreo Victron (3 Dispositivos BLE)

El sistema monitorea tres dispositivos Victron mediante **Bluetooth Low Energy (BLE)**:

1. **SmartSolar MPPT 30V**
2. **Smart Battery Sense**
3. **Cargador Blue Smart IP21/65**

### Datos Extraídos por Dispositivo

| Parámetro | Unidad |
|-----------|--------|
| Tensión | Voltios (V) |
| Corriente | Amperios (A) |
| Potencia | Vatios (W) |
| Rendimiento hoy | kWh |
| Autonomía restante | Horas (basado en consumo actual) |
| Estado de carga | Apagado / Bulk / Absorción / Flotación / Ecualización |

---

## 🌐 Interfaz Web Local

El ESP32 crea un **servidor web local** accesible desde cualquier dispositivo en la red Wi-Fi de la camper.

### Ruta Web: `http://[IP_DEL_ESP32]`

| Ruta | Acción |
|------|--------|
| `/` | Interfaz web principal (HTML + CSS + JS) |
| `/power?set=1/0` | Encender/apagar calefactor |
| `/temp?val=25` | Fijar termostato a 25°C (modo automático) |
| `/level?val=7` | Establecer nivel de potencia |
| `/level_up/down` | Subir/bajar un nivel gradualmente |
| `/disconnect` | Cerrar BLE y detener tareas de polling |
| `/connect` | Establecer conexión BLE con Vevor |
| `/api/data` | API JSON con todos los datos actualizados (cada 3s) |
| `/update` | OTA para actualizar firmware |

### Características de la Interfaz

- **Diseño responsive** optimizado para móvil/tablet
- **Tema oscuro** (#121212 background)
- **Actualización automática** cada 3 segundos
- **Alertas visuales**: batería crítica (<11.8V), error en calentador
- **Botón de desconexión** para dejar de consumir BLE

---

## 🔐 Sistema de Encriptación

### Encriptación Vevor (Protocolo Propietario)

| Característica | Valor |
|---------------|-------|
| Algoritmo | XOR con clave |
| Clave | `"xxxxxxxx"` (8 bytes) |
| Fase offset | 2 |
| Estructura comando | `0xAA 0x55 0x0C 0x22 <tipo> <valor> XX XX` |
| Checksum | Suma bytes 3-6, mod 256 → byte 7 |
| Comandos disponibles | CMD_STATUS (0x01), CMD_MODE (0x02), CMD_POWER (0x03), CMD_LEVEL_OR_TEMP (0x04) |

### Encriptación Victron (AES-CTR)

| Característica | Valor |
|---------------|-------|
| Algoritmo | AES-128 en modo CTR |
| Origen IV/Nonce | Bytes 7-8 del manufacturer data |
| Payload cifrado | Bytes 10-25 (16 bytes) |
| Claves | Distintas por dispositivo (`key_SmartSolar`, `key_SmartBatterySense`, `key_SmartBlueCharger`) |

---

## ⚙️ Tareas del Sistema

### Loop Principal

| Tarea | Frecuencia | Función |
|-------|-----------|---------|
| HandleClient | Continuo | Servidor web HTTP |
| ElegantOTA | Continuo | Gestión actualizaciones OTA |
| BLE Scan toggle | 4s ON / 2s OFF | Escanear anuncios Victron |
| Serial input | On-demand | Leer comandos "p0"/"p1" desde puerto serial |

### Tarea de Polling (RTOS)

- **Frecuencia**: Cada 3 segundos
- **Función**: Enviar comando `CMD_STATUS` para obtener estado Vevor
- **Gestión**: Se detiene automáticamente al desconectar BLE (ahorro de recursos)

---

## 🛠️ APIs Web Implementadas

```javascript
// GET /
// → Renderiza la interfaz web HTML

// POST /power?set=1
// → Encender calefactor Vevor

// POST /power?set=0
// → Apagar calefactor Vevor

// GET /temp?val=25
// → Fijar termostato a 25°C (modo automático)

// GET /level?val=7
// → Establecer nivel de potencia L-7

// GET /level_up
// → Incrementar nivel (+1, máx 10)

// GET /level_down
// → Decrementar nivel (-1, mín 1)

// POST /disconnect
// → Desconectar BLE y detener polling task

// POST /connect
// → Conectarse a Vevor e iniciar polling

// GET /api/data
// → Retorna JSON con todos los datos actualizados

// GET /update
// → Interfaz de actualización OTA (se abre en nueva pestaña)
```

---

## 📦 Bibliotecas Usadas

| Biblioteca | Función |
|-----------|---------|
| `<BLEDevice.h>` | Gestión Bluetooth Low Energy |
| `<WiFi.h>` | Conectividad Wi-Fi |
| `<WebServer.h>` | Servidor HTTP local (puerto 80) |
| `<Update.h>` | Actualizaciones OTA del firmware |
| `<ElegantOTA.h>` | Interfaz web para actualizaciones OTA |
| `<mbedtls/cipher.h>` | Encriptación AES-128 CTR para Victron |
| `<mbedtls/aes.h>` | Operaciones AES nativas ESP32 |

---

## ⚙️ Configuración Requerida (config.h)

El sketch requiere definir las siguientes variables en `config.h`:

```c
// MAC del Vevor calefactor
#define TARGET_MAC "XX:XX:XX:XX:XX:XX"
#define TARGET_MAC_STR "XX:XX:XX:XX:XX:XX"

// Direcciones de dispositivos Victron  
#define VICTRON_ADDRESS_MPT30 "XX:XX:XX:XX:XX:XX"
#define VICTRON_ADDRESS_BAT "XX:XX:XX:XX:XX:XX"
#define VICTRON_ADDRESS_CHARGER "XX:XX:XX:XX:XX:XX"

// Claves de encriptación Victron (24 bytes cada una)
byte key_SmartSolar[24] = {...};
byte key_SmartBatterySense[24] = {...};
byte key_SmartBlueCharger[24] = {...};

// Credenciales WiFi
#define WIFI_SSID "nombre_red"
#define WIFI_PASSWORD "contraseña"

// Capacidad de batería (para calcular autonomía)
#define BATTERY_CAPACITY_AH 105
```

---

## 📊 Flujo de Conexión BLE

### Vevor Calefactor

1. Conectar a MAC específica (pública o aleatoria)
2. Obtener servicio UUID `0000ffe0-0000-1000-8000-00805f9b34fb`
3. Registrar characteristic de características (`CHAR_UUID`)
4. Habilitar notificaciones (callback: `notificationCallback`)
5. Enviar comandos vía `writeValue()` con checksum

### Dispositivos Victron

1. Iniciar escaneo BLE (intervalo 200ms, ventana 50ms)
2. Detectar por manufacturer data header (`0xE1 0x02 0x10`)
3. Extraer Nonce de bytes 7-8
4. Copiar payload cifrado bytes 10-25
5. Descifrar con AES-CTR usando clave específica del dispositivo
6. Parsear datos binarios resultantes

---

## 🧠 Información del Sistema de Análisis

| Parámetro | Valor |
|-----------|-------|
| **LLM utilizado** | qwen3.5-9b-32k:latest (Ollama) |
| **Sistema operativo** | macOS (darwin) |
| **Analista** | Qwen 3.5 Model |

---

## 🔑 Características de Seguridad

### ✅ Implementadas

1. **Encriptación de comandos Vevor**: Protocolo propietario con XOR y checksum
2. **Encriptación de datos Victron**: AES-128 CTR con IV dinámico por paquete
3. **Autenticación MAC**: Conexión BLE solo a direcciones específicas conocidas

### ⚠️ Consideraciones de Seguridad

| Punto | Recomendación |
|-------|--------------|
| Claves hardcodeadas | Las claves Vevor y Victron están hardcoded en el firmware |
| Protocolo Vevor XOR | Es criptografía muy débil (XOR con clave repetible), solo obscura datos |
| Sin HTTPS | El servidor web es HTTP (no recomendado para redes públicas) |
| OTA sin autenticación adicional | EleganteOTA permite actualización desde cualquier cliente en la red |

---

## 📈 Resumen de Funcionalidad por Componente

```
┌─────────────────────────────────────────────────────────────────┐
│                        CONTROL CENTRAL                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────┐          ┌─────────────────────────────┐  │
│  │     Vevor        │    BLE    │      Interfaz Web           │  │
│  │   Calefactor     │◄────────► │         Local               │  │
│  │                  │  (XOR)   │  • Control ON/OFF           │  │
│  │  - Poder         │          │  • Ajuste nivel L1-L10      │  │
│  ├──────┬───────────┤          │  • Termostato 8-36°C        │  │
│  │Status│ Datos     │ HTTP/GET │  • API JSON /api/data      │  │
│  │Temps │ + Error   │ 1042    │  • OTA /update              │  │
│  └──────┴───────────┘          │  • Alertas visuales         │  │
│                                └─────────────────────────────┘  │
│                                                                   │
│  ┌──────────────────┐   BLE    ┌─────────────────────────────┐  │
│  │     SmartSolar   │◄────────►│       Polling Task          │  │
│  │   MPPT 30V       │  (AES)   │  • Enviar CMD_STATUS       │  │
│  │                  │          │    cada 3s                 │  │
│  ├──────┬───────────┤          └─────────────────────────────┘  │
│  │Volt  │Corriente  │                                            │
│  ├──────┴───────────┤                                            │
│  │    Potencia      │                                            │
│  ├──────┬───────────┤                                            │
│  │ Rend |   Tiempo │                                            │
│  └──────┴───────────┘                                            │
│                                                                   │
│  ┌──────────────────┐   BLE    ┌─────────────────────────────┐  │
│  │    SmartBattery  │◄────────►│  Scanner BLE                │  │
│  │         Sense    │  (AES)   │  • Interval: 200ms         │  │
│  │                  │          │  • Ventana: 50ms          │  │
│  └──────┬───────────┘          │  • Toggle automático      │  │
│          │                      │  (4s ON / 2s OFF)         │  │
│          │                      │                            │
│          └──────────────────────┼─────────────────────────────┘
                                  │
                  ┌────────────────▼─────────────────┐
                  │     Cargador Blue Smart           │
                  │      IP21 / 65W                   │
                  ├───────────────────────────────────┤
                  │   • Estado carga                 │
                  │   • Voltaje, Corriente, Potencia │
                  │   • Autonomía estimada           │
                  └───────────────────────────────────┘

```

---

## ✅ Conclusión

Este firmware implementa un **panel de control centralizado** que:

1. **Controla** el calefactor Vevor ESP32 (on/off, potencia, termostato)
2. **Monitorea en tiempo real** 3 dispositivos Victron con descifrado AES-CTR
3. **Proporciona interfaz web responsive** accesible desde cualquier dispositivo conectado a la red
4. **Ofrece persistencia de configuración** mediante variables globales
5. **Gestiona recursos eficientemente** con tareas RTOS y BLE toggle automático

Es ideal para usuarios que quieren unificar el control de múltiples sistemas eléctricos en una camper van, con acceso remoto vía smartphone/tablet desde cualquier lugar del vehículo (siempre dentro del rango Wi-Fi).
