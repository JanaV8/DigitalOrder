# 🍽️ Digital Order

Sistema de gestión de pedidos para restaurantes, desarrollado en **Python** con interfaz gráfica de escritorio (**PyQt5**) y persistencia en **MySQL**.

Permite digitalizar el flujo completo de atención en un restaurante: selección de mesa, toma de pedido desde un menú visual, envío a cocina y seguimiento del estado de cada pedido, con roles diferenciados para Administrador, Mozo y Cocinero.

---

## 📋 Descripción general

Digital Order centraliza la operación diaria de un restaurante en una única aplicación de escritorio. Cada rol del local (administración, salón y cocina) tiene su propia pantalla y permisos, lo que evita errores de comunicación entre mesas y cocina y agiliza la gestión del menú y el stock de ingredientes.

## ✨ Funcionalidades principales

- **Mapa de mesas** — vista de las mesas disponibles y ocupadas, con bloqueo automático de la mesa mientras tiene un pedido activo.
- **Menú interactivo** — listado de platos con imagen, descripción y precio; los platos sin stock de ingredientes suficiente se muestran deshabilitados.
- **Carrito de pedido** — agregar, aumentar, reducir o eliminar platos antes de confirmar, con cálculo del total en tiempo real.
- **Gestión de pedidos en cocina** — visualización de pedidos agrupados por mesa, asignación de cocinero y actualización del estado del pedido.
- **Panel de administración**:
  - Alta, modificación y eliminación de administradores, mozos y cocineros.
  - Edición del menú (nombre, descripción, precio, ingredientes, imagen).
  - Edición de ingredientes y control de stock.
  - Historial de pedidos.
- **Autenticación por rol** — inicio de sesión independiente para Administrador, Mozo y Cocinero, con opción de mostrar/ocultar contraseña.

## 🛠️ Stack tecnológico

| Componente            | Tecnología               |
|------------------------|---------------------------|
| Lenguaje               | Python                    |
| Interfaz gráfica       | PyQt5                     |
| Base de datos          | MySQL (vía `PyMySQL`)     |

## 📁 Estructura del proyecto

```
DigitalOrder/
├── UIDigitalOrder.py    # Interfaz gráfica y navegación entre pantallas (PyQt5)
├── Administrador.py     # Lógica y acceso a datos de administradores
├── Cocinero.py          # Lógica y acceso a datos de cocineros
├── Mozo.py              # Lógica y acceso a datos de mozos
├── Pedido.py            # Lógica de carrito, pedidos y mesas
├── Plato.py             # Lógica del menú y disponibilidad de platos
├── Ingredientes.py      # Lógica de stock de ingredientes
└── Iconos/               # Recursos gráficos de la interfaz
```

## 🚀 Instalación y ejecución

### Prerrequisitos

- Python 3.x
- Servidor MySQL accesible
- Dependencias: `PyQt5`, `pymysql`

### Pasos

1. Cloná el repositorio:
   ```bash
   git clone https://github.com/JanaV8/DigitalOrder.git
   cd DigitalOrder
   ```

2. Instalá las dependencias:
   ```bash
   pip install pyqt5 pymysql
   ```

3. Configurá la conexión a la base de datos en los módulos correspondientes (host, usuario, contraseña y nombre de la base de datos de MySQL).

4. Ejecutá la aplicación:
   ```bash
   python UIDigitalOrder.py
   ```

## 📌 Estado del proyecto

Proyecto desarrollado como trabajo académico (tesis), centrado en la digitalización del proceso de toma de pedidos en restaurantes mediante una aplicación de escritorio con roles diferenciados.
