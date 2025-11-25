# 📡 Servidor IoT Python - `servidor_iot.py`

Script Python que orquesta el servidor TCP/IP de C++ para recibir eventos de dispositivos IoT (cámaras de reconocimiento de placas) y gestionar el parqueadero.

## 📋 Tabla de Contenidos

- [¿Qué es?](#-qué-es)
- [Arquitectura](#-arquitectura)
- [Instalación](#-instalación)
- [Uso Básico](#-uso-básico)
- [Características](#-características)
- [API del ServidorIoT](#-api-del-servidoriot)
- [Callbacks y Eventos](#-callbacks-y-eventos)
- [Menú Interactivo](#-menú-interactivo)
- [Integración con Flask](#-integración-con-flask)
- [Ejemplos Avanzados](#-ejemplos-avanzados)
- [Troubleshooting](#-troubleshooting)

## 🎯 ¿Qué es?

`servidor_iot.py` es un **wrapper Python** que:
- Crea y controla el servidor TCP/IP de C++
- Recibe callbacks cuando dispositivos envían eventos
- Guarda automáticamente en la base de datos SQLite
- Proporciona interfaz de monitoreo en tiempo real
- Puede ejecutarse standalone o integrado con Flask

## 🏗️ Arquitectura

```
┌──────────────────────────────────────────────────────────┐
│                   servidor_iot.py                        │
│                  (Capa de Python)                        │
│                                                          │
│  ┌─────────────────────────────────────────────────┐   │
│  │  ServidorIoT (Clase Python)                     │   │
│  │  - Crea parqueadero C++                         │   │
│  │  - Crea servidor TCP/IP C++                     │   │
│  │  - Configura callbacks                          │   │
│  │  - Maneja threading                             │   │
│  │  - Guarda en DB                                 │   │
│  └──────────────────┬──────────────────────────────┘   │
│                     │                                    │
│                     ▼                                    │
│  ┌─────────────────────────────────────────────────┐   │
│  │  parqueadero_cpp (Módulo C++ compilado)        │   │
│  │  - Parqueadero (lógica core)                    │   │
│  │  - ServidorParqueadero (TCP/IP)                 │   │
│  └──────────────────┬──────────────────────────────┘   │
│                     │                                    │
└─────────────────────┼────────────────────────────────────┘
                      │
                      ▼
              ┌───────────────┐
              │  Socket TCP   │
              │  Puerto 8080  │
              └───────┬───────┘
                      │
                      ▼
        ┌─────────────────────────┐
        │  Dispositivos IoT       │
        │  (cliente_dispositivo)  │
        └─────────────────────────┘
```

## 📥 Instalación

### Requisitos Previos

```bash
# 1. Compilar el módulo C++
make

# 2. Verificar que existe
ls -la parqueadero_cpp.so  # Linux/Mac
dir parqueadero_cpp.pyd    # Windows

# 3. Verificar database.py existe
ls database.py
```

### Dependencias Python

```bash
pip install flask werkzeug
```

## 🚀 Uso Básico

### Ejecución Simple

```bash
python servidor_iot.py
```

Salida:
```
╔════════════════════════════════════════╗
║  Sistema de Parqueadero IoT            ║
║  Servidor de Dispositivos Remotos      ║
╚════════════════════════════════════════╝

🚀 INICIANDO SERVIDOR IoT
============================================================
✅ Servidor iniciado en puerto 8080
✅ Servidor escuchando en puerto 8080
📡 Esperando dispositivos IoT...
🅿️  Capacidad: 20 carros, 30 motos
============================================================

💡 Tip: Ejecuta el cliente en otra terminal:
   Linux/Mac: ./cliente_dispositivo
   Windows:   cliente_dispositivo.exe

⌨️  Presiona Ctrl+C para menú interactivo
```

### Con Parámetros Personalizados

```python
# servidor_custom.py
from servidor_iot import ServidorIoT

servidor = ServidorIoT(
    capacidad_carros=50,   # 50 espacios de carros
    capacidad_motos=100,   # 100 espacios de motos
    puerto=9090            # Puerto personalizado
)

servidor.iniciar()
servidor.ejecutar_interactivo()
```

## ✨ Características

### 1. **Threading Automático**
El servidor corre en un thread separado, no bloquea Python:

```python
servidor.iniciar()  # No bloquea
# Puedes hacer otras cosas aquí
servidor.mostrar_estado()
```

### 2. **Callbacks en Tiempo Real**
Recibe notificaciones instantáneas de eventos:

```python
def _manejar_evento(tipo, placa, tipo_vehiculo, exito):
    print(f"Evento: {tipo} - {placa} - {'✅' if exito else '❌'}")
```

### 3. **Persistencia Automática**
Guarda en SQLite sin intervención:

```python
if exito and tipo == "ENTRADA":
    self.db.registrar_entrada(placa, tipo_vehiculo, espacio, "dispositivo_iot")
```

### 4. **Estadísticas en Tiempo Real**

```python
servidor.mostrar_estado()
```

Salida:
```
============================================================
📊 ESTADO DEL PARQUEADERO
============================================================
🚗 Espacios carros disponibles: 15
🏍️  Espacios motos disponibles:  25
📍 Vehículos dentro: 8
🔔 Eventos procesados: 47

📋 Vehículos actuales:
   • ABC123 - Tarifa actual: $6,000
   • DEF456 - Tarifa actual: $4,000
   • GHI789 - Tarifa actual: $2,000
============================================================
```

## 🔌 API del ServidorIoT

### Constructor

```python
ServidorIoT(capacidad_carros=20, capacidad_motos=30, puerto=8080)
```

**Parámetros:**
- `capacidad_carros` (int): Espacios para carros
- `capacidad_motos` (int): Espacios para motos
- `puerto` (int): Puerto TCP/IP para escuchar

**Ejemplo:**
```python
servidor = ServidorIoT(
    capacidad_carros=100,
    capacidad_motos=200,
    puerto=8080
)
```

### Métodos Principales

#### `iniciar()`
Inicia el servidor TCP/IP.

```python
if servidor.iniciar():
    print("Servidor iniciado correctamente")
else:
    print("Error al iniciar servidor")
```

**Retorna:** `bool` - True si fue exitoso

---

#### `detener()`
Detiene el servidor y limpia recursos.

```python
servidor.detener()
```

**Nota:** Se llama automáticamente al salir del programa.

---

#### `mostrar_estado()`
Muestra el estado actual del parqueadero.

```python
servidor.mostrar_estado()
```

**Salida:**
- Espacios disponibles (carros y motos)
- Vehículos dentro con tarifas actuales
- Eventos procesados

---

#### `ejecutar_interactivo()`
Inicia el menú interactivo (bloquea hasta salir).

```python
servidor.ejecutar_interactivo()
```

**Características:**
- Menú con opciones
- Consultas en tiempo real
- Salida controlada

---

### Propiedades

```python
servidor.parqueadero       # Objeto Parqueadero C++
servidor.servidor          # Objeto ServidorParqueadero C++
servidor.db               # Objeto Database (SQLite)
servidor.ejecutando       # bool - Estado del servidor
servidor.puerto           # int - Puerto configurado
servidor.eventos_procesados  # int - Contador de eventos
```

## 🔔 Callbacks y Eventos

### Callback Interno

El servidor define un callback que se ejecuta cada vez que un dispositivo envía un evento:

```python
def _manejar_evento(self, tipo, placa, tipo_vehiculo, exito):
    """
    Callback llamado por C++ cuando llega un evento
    
    Parámetros:
    - tipo: "ENTRADA" o "SALIDA"
    - placa: str - Placa del vehículo
    - tipo_vehiculo: str - "carro" o "moto"
    - exito: bool - Si la operación fue exitosa
    """
    self.eventos_procesados += 1
    timestamp = datetime.now().strftime('%Y-%m-%d %H:%M:%S')
    
    # Mostrar en consola
    print(f"🔔 EVENTO #{self.eventos_procesados}")
    print(f"Tipo:     {tipo}")
    print(f"Placa:    {placa}")
    print(f"Estado:   {'✅ ÉXITO' if exito else '❌ RECHAZADO'}")
    
    # Guardar en BD si fue exitoso
    if exito and tipo == "ENTRADA":
        self.db.registrar_entrada(placa, tipo_vehiculo, espacio, "dispositivo_iot")
    elif exito and tipo == "SALIDA":
        tarifa = self.parqueadero.calcular_tarifa(placa)
        self.db.registrar_salida(placa, tarifa, "dispositivo_iot")
```

### Callback Personalizado

Puedes agregar tu propio callback:

```python
def mi_callback(tipo, placa, tipo_vehiculo, exito):
    if exito:
        # Enviar notificación
        enviar_email(f"Entrada de {placa}")
        # Actualizar dashboard web
        actualizar_websocket({"tipo": tipo, "placa": placa})

# No disponible directamente, pero puedes modificar la clase
```

### Ejemplo de Evento

**Cliente envía:**
```
ENTRADA|ABC123|carro|CAMARA-01
```

**Servidor Python recibe callback:**
```python
_manejar_evento(
    tipo="ENTRADA",
    placa="ABC123",
    tipo_vehiculo="carro",
    exito=True
)
```

**Salida en consola:**
```
============================================================
🔔 EVENTO #5
============================================================
Tipo:     ENTRADA
Placa:    ABC123
Vehículo: carro
Estado:   ✅ ÉXITO
Hora:     2024-01-15 14:30:25
============================================================
```

## 🎮 Menú Interactivo

Al presionar `Ctrl+C` o llamar `ejecutar_interactivo()`:

```
┌─────────────────────────────────┐
│  SERVIDOR IoT - MENÚ            │
├─────────────────────────────────┤
│  1. Mostrar estado              │
│  2. Listar vehículos            │
│  3. Info de vehículo            │
│  4. Estadísticas                │
│  5. Salir                       │
└─────────────────────────────────┘
Opción: 
```

### Opción 1: Mostrar Estado

```
============================================================
📊 ESTADO DEL PARQUEADERO
============================================================
🚗 Espacios carros disponibles: 15
🏍️  Espacios motos disponibles:  25
📍 Vehículos dentro: 8
🔔 Eventos procesados: 47
============================================================
```

### Opción 2: Listar Vehículos

```
📋 Vehículos en el parqueadero:
   • ABC123
   • DEF456
   • GHI789
```

### Opción 3: Info de Vehículo

```
Placa: ABC123

Placa: ABC123
Tipo: carro
Espacio: 5
Entrada: 2024-01-15 14:30:00
Tarifa actual: $6,000
```

### Opción 4: Estadísticas

```
========================================
📈 ESTADÍSTICAS
========================================
Total vehículos: 145
Total carros: 80
Total motos: 65
Recaudado: $435,000
========================================
```

## 🌐 Integración con Flask

Puedes ejecutar el servidor IoT **simultáneamente** con Flask:

### Opción 1: Procesos Separados (Recomendado)

**Terminal 1 - Servidor IoT:**
```bash
python servidor_iot.py
```

**Terminal 2 - Flask:**
```bash
python app.py
```

**Ventajas:**
- Independientes
- Fácil de debuggear
- Pueden reiniciarse por separado

### Opción 2: Integrado en Flask

```python
# app_con_iot.py
from flask import Flask
from servidor_iot import ServidorIoT
import threading

app = Flask(__name__)
servidor_iot = ServidorIoT(20, 30, 8080)

def iniciar_servidor_iot():
    servidor_iot.iniciar()
    # El servidor corre en su propio thread

# Iniciar al arrancar Flask
thread_iot = threading.Thread(target=iniciar_servidor_iot, daemon=True)
thread_iot.start()

@app.route('/')
def index():
    return "Servidor IoT corriendo en fondo"

if __name__ == '__main__':
    try:
        app.run(debug=True, port=5000)
    finally:
        servidor_iot.detener()
```

### Opción 3: Puerto Diferente

```python
# Servidor IoT en 8080
servidor_iot = ServidorIoT(puerto=8080)

# Flask en 5000
app.run(port=5000)
```

## 💡 Ejemplos Avanzados

### 1. Servidor con Logging

```python
import logging
from servidor_iot import ServidorIoT

# Configurar logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('servidor_iot.log'),
        logging.StreamHandler()
    ]
)

servidor = ServidorIoT(20, 30, 8080)
servidor.iniciar()

try:
    while True:
        time.sleep(10)
        logging.info(f"Eventos procesados: {servidor.eventos_procesados}")
except KeyboardInterrupt:
    servidor.detener()
```

### 2. Servidor con Notificaciones

```python
from servidor_iot import ServidorIoT
import smtplib

class ServidorIoTConNotificaciones(ServidorIoT):
    def _manejar_evento(self, tipo, placa, tipo_vehiculo, exito):
        # Llamar al método padre
        super()._manejar_evento(tipo, placa, tipo_vehiculo, exito)
        
        # Notificación adicional
        if exito and tipo == "ENTRADA":
            self.enviar_notificacion(f"Entrada: {placa}")
    
    def enviar_notificacion(self, mensaje):
        # Implementar envío de email, SMS, etc.
        print(f"📧 Notificación: {mensaje}")

servidor = ServidorIoTConNotificaciones(20, 30, 8080)
servidor.iniciar()
servidor.ejecutar_interactivo()
```

### 3. Múltiples Servidores (Diferentes Puertos)

```python
from servidor_iot import ServidorIoT
import threading

# Servidor para entrada (puerto 8080)
servidor_entrada = ServidorIoT(20, 30, 8080)

# Servidor para salida (puerto 8081)
servidor_salida = ServidorIoT(20, 30, 8081)

# Iniciar ambos
servidor_entrada.iniciar()
servidor_salida.iniciar()

print("Servidores ejecutando en puertos 8080 y 8081")

try:
    while True:
        time.sleep(1)
except KeyboardInterrupt:
    servidor_entrada.detener()
    servidor_salida.detener()
```

### 4. API REST sobre el Servidor IoT

```python
from flask import Flask, jsonify
from servidor_iot import ServidorIoT
import threading

app = Flask(__name__)
servidor = ServidorIoT(20, 30, 8080)

# Iniciar en background
threading.Thread(target=servidor.iniciar, daemon=True).start()

@app.route('/api/estado')
def api_estado():
    return jsonify({
        'espacios_carros': servidor.parqueadero.espacios_disponibles_carros(),
        'espacios_motos': servidor.parqueadero.espacios_disponibles_motos(),
        'vehiculos_dentro': len(servidor.parqueadero.listar_vehiculos()),
        'eventos_procesados': servidor.eventos_procesados
    })

@app.route('/api/vehiculos')
def api_vehiculos():
    vehiculos = servidor.parqueadero.listar_vehiculos()
    return jsonify(vehiculos)

if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

## 🐛 Troubleshooting

### Error: "ModuleNotFoundError: No module named 'parqueadero_cpp'"

**Causa:** El módulo C++ no está compilado.

**Solución:**
```bash
make
# o
make module
```

### Error: "Address already in use"

**Causa:** Puerto 8080 ocupado por otro proceso.

**Solución:**
```bash
# Matar proceso en Linux/Mac
lsof -ti:8080 | xargs kill -9

# Windows
netstat -ano | findstr :8080
taskkill /PID <PID> /F

# O cambiar puerto
servidor = ServidorIoT(puerto=9090)
```

### Error: "ModuleNotFoundError: No module named 'database'"

**Causa:** Falta el archivo `database.py`.

**Solución:** Asegúrate de tener `database.py` en el mismo directorio.

### El servidor se detiene inmediatamente

**Causa:** No hay loop que mantenga el programa vivo.

**Solución:**
```python
servidor.iniciar()
servidor.ejecutar_interactivo()  # Esto bloquea hasta que salgas
```

### No recibo eventos del cliente

**Verificaciones:**
1. ¿El servidor está ejecutando? → `servidor.ejecutando` debe ser `True`
2. ¿El cliente se conecta correctamente? → Ver mensajes del cliente
3. ¿Mismo puerto? → Cliente y servidor deben usar mismo puerto
4. ¿Firewall bloqueando? → Revisar firewall

## 📚 Referencia Rápida

### Comandos Principales

```bash
# Iniciar servidor
python servidor_iot.py

# Con puerto personalizado (editando el archivo)
# servidor = ServidorIoT(puerto=9090)

# Ver logs en tiempo real
tail -f servidor_iot.log  # Si implementaste logging
```

### Uso Programático

```python
from servidor_iot import ServidorIoT

# Crear
servidor = ServidorIoT(20, 30, 8080)

# Iniciar
if servidor.iniciar():
    print("✅ Servidor iniciado")

# Monitorear
while servidor.ejecutando:
    servidor.mostrar_estado()
    time.sleep(10)

# Detener
servidor.detener()
```

## 🔗 Ver También

- [README_IoT.md](README_IoT.md) - Documentación completa del sistema IoT
- [README.md](README.md) - Documentación principal del proyecto
- [database.py](database.py) - Módulo de base de datos
- [cliente_dispositivo.cpp](cliente_dispositivo.cpp) - Cliente IoT

## 📝 Notas

- El servidor usa **threading** para no bloquear
- Los callbacks se ejecutan en el **thread del servidor**
- La base de datos es **thread-safe** (SQLite)
- Ctrl+C activa el menú interactivo sin detener el servidor
- El servidor se detiene automáticamente al salir del programa