# 🔗 Bindings con pybind11

Los bindings son el **puente** entre el código C++ de alto rendimiento y la flexibilidad de Python. pybind11 hace este proceso simple y eficiente.

## 🎯 ¿Qué es pybind11?

pybind11 es una librería header-only que permite:
- Exponer clases y funciones de C++ a Python
- Conversión automática de tipos
- Manejo de memoria automático
- Generación de documentación

## 📂 Archivo: `cpp/bindings.cpp`

Este es el único archivo que necesitas para crear los bindings.

```cpp
#include <pybind11/pybind11.h>
#include <pybind11/stl.h>  // Para std::vector, std::string, etc.
#include "parqueadero.hpp"

namespace py = pybind11;

PYBIND11_MODULE(parqueadero_cpp, m) {
    // Documentación del módulo
    m.doc() = "Sistema de gestión de parqueadero en C++";
    
    // Exponer la clase Parqueadero
    py::class_<Parqueadero>(m, "Parqueadero")
        // Constructor
        .def(py::init<int, int, double, double>(),
             py::arg("cap_carros"),
             py::arg("cap_motos"),
             py::arg("tarifa_carro") = 3000.0,
             py::arg("tarifa_moto") = 2000.0,
             "Constructor del parqueadero")
        
        // Métodos
        .def("registrar_entrada", &Parqueadero::registrar_entrada,
             py::arg("placa"), py::arg("tipo"),
             "Registra la entrada de un vehículo")
        
        .def("registrar_salida", &Parqueadero::registrar_salida,
             py::arg("placa"),
             "Registra la salida de un vehículo")
        
        .def("vehiculo_presente", &Parqueadero::vehiculo_presente,
             py::arg("placa"),
             "Verifica si un vehículo está en el parqueadero")
        
        .def("espacios_disponibles_carros", 
             &Parqueadero::espacios_disponibles_carros,
             "Retorna el número de espacios disponibles para carros")
        
        .def("espacios_disponibles_motos", 
             &Parqueadero::espacios_disponibles_motos,
             "Retorna el número de espacios disponibles para motos")
        
        .def("listar_vehiculos", &Parqueadero::listar_vehiculos,
             "Lista todas las placas de vehículos presentes")
        
        .def("info_vehiculo", &Parqueadero::info_vehiculo,
             py::arg("placa"),
             "Obtiene información detallada de un vehículo")
        
        .def("calcular_tarifa", &Parqueadero::calcular_tarifa,
             py::arg("placa"),
             "Calcula la tarifa actual de un vehículo");
}
```

## 🔄 Conversiones Automáticas de Tipos

pybind11 convierte automáticamente entre tipos de C++ y Python:

| C++ | Python | Ejemplo |
|-----|--------|---------|
| `int` | `int` | `20` ↔ `20` |
| `double` | `float` | `3.14` ↔ `3.14` |
| `bool` | `bool` | `true` ↔ `True` |
| `std::string` | `str` | `"ABC123"` ↔ `"ABC123"` |
| `std::vector<T>` | `list[T]` | `{"A", "B"}` ↔ `["A", "B"]` |
| `std::map<K,V>` | `dict[K,V]` | `{1: "a"}` ↔ `{1: "a"}` |

### Ejemplo de Conversión

**C++:**
```cpp
std::vector<std::string> listar_vehiculos() {
    return {"ABC123", "DEF456", "GHI789"};
}
```

**Python recibe:**
```python
vehiculos = parqueadero.listar_vehiculos()
# vehiculos = ["ABC123", "DEF456", "GHI789"]  <- lista de Python
print(type(vehiculos))  # <class 'list'>
```

## 🏗️ Anatomía de un Binding

### 1. Macro PYBIND11_MODULE

```cpp
PYBIND11_MODULE(parqueadero_cpp, m)
//               ^                ^
//               |                |
//        Nombre del módulo    Variable del módulo
```

- **`parqueadero_cpp`**: Nombre que usarás en Python (`import parqueadero_cpp`)
- **`m`**: Variable que representa el módulo

### 2. Exponer una Clase

```cpp
py::class_<Parqueadero>(m, "Parqueadero")
//         ^            ^   ^
//         |            |   |
//    Tipo C++      Módulo  Nombre en Python
```

### 3. Definir Constructor

```cpp
.def(py::init<int, int, double, double>(),
//            ^
//            |
//   Tipos de los parámetros del constructor
     py::arg("cap_carros"),      // Nombre del parámetro
     py::arg("cap_motos"),
     py::arg("tarifa_carro") = 3000.0,  // Valor por defecto
     py::arg("tarifa_moto") = 2000.0,
     "Constructor del parqueadero")      // Docstring
```

**Uso desde Python:**
```python
# Todos los argumentos
p = parqueadero_cpp.Parqueadero(20, 30, 3000.0, 2000.0)

# Con valores por defecto
p = parqueadero_cpp.Parqueadero(20, 30)

# Con nombres de parámetros
p = parqueadero_cpp.Parqueadero(
    cap_carros=20,
    cap_motos=30,
    tarifa_carro=2500
)
```

### 4. Exponer Métodos

```cpp
.def("registrar_entrada",           // Nombre en Python
     &Parqueadero::registrar_entrada,  // Puntero al método C++
     py::arg("placa"),              // Primer parámetro
     py::arg("tipo"),               // Segundo parámetro
     "Registra la entrada")         // Docstring
```

**Uso desde Python:**
```python
resultado = p.registrar_entrada("ABC123", "carro")
# o con nombres
resultado = p.registrar_entrada(placa="ABC123", tipo="carro")
```

## 📝 Docstrings y Help

Los docstrings que defines en C++ están disponibles en Python:

```python
import parqueadero_cpp

help(parqueadero_cpp.Parqueadero)
# Muestra toda la documentación

help(parqueadero_cpp.Parqueadero.registrar_entrada)
# Muestra documentación del método específico
```

**Salida:**
```
registrar_entrada(self, placa: str, tipo: str) -> str
    Registra la entrada de un vehículo
```

## 🔧 Includes Importantes

### pybind11/pybind11.h
```cpp
#include <pybind11/pybind11.h>
```
Funcionalidad básica de pybind11.

### pybind11/stl.h
```cpp
#include <pybind11/stl.h>
```
**Esencial** para conversión automática de:
- `std::vector` → `list`
- `std::map` → `dict`
- `std::set` → `set`
- `std::pair` → `tuple`

**Sin este include:**
```python
vehiculos = p.listar_vehiculos()  # ❌ Error: no conversion
```

**Con este include:**
```python
vehiculos = p.listar_vehiculos()  # ✅ Funciona: ["ABC123", ...]
```

## 🎨 Técnicas Avanzadas

### 1. Valores por Defecto

```cpp
.def(py::init<int, int, double, double>(),
     py::arg("cap_carros"),
     py::arg("cap_motos"),
     py::arg("tarifa_carro") = 3000.0,  // ← Valor por defecto
     py::arg("tarifa_moto") = 2000.0)    // ← Valor por defecto
```

### 2. Argumentos Nombrados (Keyword Arguments)

```cpp
py::arg("placa")  // Permite llamar como: func(placa="ABC123")
```

Sin `py::arg`:
```python
p.registrar_entrada("ABC123", "carro")  # ✅ OK
p.registrar_entrada(placa="ABC123", tipo="carro")  # ❌ Error
```

Con `py::arg`:
```python
p.registrar_entrada("ABC123", "carro")  # ✅ OK
p.registrar_entrada(placa="ABC123", tipo="carro")  # ✅ OK
```

### 3. Métodos Constantes

```cpp
// C++
int espacios_disponibles_carros() const;

// pybind11
.def("espacios_disponibles_carros", 
     &Parqueadero::espacios_disponibles_carros)
```

pybind11 maneja automáticamente el `const`.

### 4. Sobrecarga de Métodos

Si tienes métodos sobrecargados en C++:

```cpp
// C++
void registrar(const std::string& placa);
void registrar(const std::string& placa, const std::string& tipo);

// pybind11
.def("registrar", 
     py::overload_cast<const std::string&>(&Clase::registrar))
.def("registrar", 
     py::overload_cast<const std::string&, const std::string&>(&Clase::registrar))
```

## 🔨 Proceso de Compilación

### Paso 1: Compilar a Objeto

```bash
g++ -c -fPIC cpp/parqueadero.cpp -o parqueadero.o
g++ -c -fPIC cpp/bindings.cpp \
    $(python3 -m pybind11 --includes) \
    -o bindings.o
```

### Paso 2: Linkar en Librería Compartida

```bash
g++ -shared parqueadero.o bindings.o \
    -o parqueadero_cpp$(python3-config --extension-suffix)
```

### Todo en Un Comando (Makefile)

```bash
make
```

## 🐍 Uso desde Python

### Importar el Módulo

```python
import parqueadero_cpp
```

### Crear Instancia

```python
parqueadero = parqueadero_cpp.Parqueadero(20, 30, 3000.0, 2000.0)
```

### Llamar Métodos

```python
# Strings se convierten automáticamente
resultado = parqueadero.registrar_entrada("ABC123", "carro")

# Los retornos también se convierten
espacios = parqueadero.espacios_disponibles_carros()  # int

# Listas se convierten automáticamente
vehiculos = parqueadero.listar_vehiculos()  # list[str]

# Puedes iterar directamente
for placa in parqueadero.listar_vehiculos():
    print(placa)
```

## 🧪 Testing de Bindings

### Test Básico

```python
import parqueadero_cpp

# Crear instancia
p = parqueadero_cpp.Parqueadero(10, 20)

# Probar entrada
resultado = p.registrar_entrada("TEST001", "carro")
assert resultado.startswith("OK")

# Verificar espacios
assert p.espacios_disponibles_carros() == 9

# Probar salida
resultado = p.registrar_salida("TEST001")
assert resultado.startswith("OK")

# Verificar espacios restaurados
assert p.espacios_disponibles_carros() == 10

print("✅ Todos los tests pasaron")
```

## ⚠️ Errores Comunes

### 1. Error: "No module named 'parqueadero_cpp'"

**Causa:** El módulo no está compilado o no está en el PATH.

**Solución:**
```bash
# Compilar
make

# Verificar que existe
ls -la parqueadero_cpp.so  # Linux/Mac
dir parqueadero_cpp.pyd    # Windows
```

### 2. Error: "undefined symbol"

**Causa:** Falta linkar algún código o librería.

**Solución:** Verificar que estás compilando TODOS los .cpp:
```bash
g++ ... cpp/parqueadero.cpp cpp/bindings.cpp ...
```

### 3. Error: "no conversion for return value"

**Causa:** Falta `#include <pybind11/stl.h>`

**Solución:**
```cpp
#include <pybind11/stl.h>  // ← Agregar esta línea
```

### 4. Error: "incompatible types"

**Causa:** pybind11 no sabe cómo convertir el tipo.

**Solución:** Usa tipos estándar (int, double, string, vector) o define conversiones custom.

## 📊 Overhead de Performance

pybind11 tiene **muy poco overhead**:

| Operación | Overhead |
|-----------|----------|
| Llamada a función simple | ~50 nanosegundos |
| Conversión int/double | Casi 0 |
| Conversión string | Mínimo (copia) |
| Conversión vector | Proporcional al tamaño |

Para operaciones computacionalmente intensivas (como las del parqueadero), el overhead es **insignificante** comparado con el beneficio de usar C++.

## 🔗 Ver También

- [Librería C++](CPP-Library) - Documentación del código C++
- [API Reference](API-Reference) - Métodos disponibles
- [pybind11 Docs](https://pybind11.readthedocs.io/) - Documentación oficial