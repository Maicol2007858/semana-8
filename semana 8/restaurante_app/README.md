# Sistema de Restaurante

## Estudiante

Maicol Alexander Castillo Perea

## Descripción

Este proyecto corresponde a la actividad de la Semana 8 de Programación Orientada a Objetos. El sistema permite registrar y listar productos, bebidas y clientes mediante un menú interactivo en consola.

La aplicación fue desarrollada utilizando una estructura modular y aplicando los principios SOLID solicitados.

---

## Estructura del proyecto

```
restaurante_app/
│
├── modelos/
│   ├── __init__.py
│   ├── producto.py
│   ├── bebida.py
│   └── cliente.py
│
├── servicios/
│   ├── __init__.py
│   └── restaurante.py
│
└── main.py

README.md
```

---

## Responsabilidad de las clases

### Producto

Representa un producto del restaurante mediante los atributos:

- Código
- Nombre
- Categoría
- Precio

También implementa el método `mostrar_informacion()`.

### Bebida

Hereda de la clase Producto e incorpora un atributo adicional:

- Tamaño

Además sobrescribe el método `mostrar_informacion()`.

### Cliente

Representa un cliente mediante:

- Identificación
- Nombre
- Correo electrónico

### Restaurante

Administra las listas de productos y clientes.

Sus responsabilidades son:

- Registrar productos.
- Registrar bebidas.
- Registrar clientes.
- Validar códigos repetidos.
- Validar identificaciones repetidas.
- Listar la información utilizando polimorfismo.

### main.py

Coordina la interacción con el usuario mediante un menú por consola y llama a los métodos del servicio Restaurante.

---

## Relación entre Producto y Bebida

La clase Bebida hereda de Producto porque una bebida es un tipo de producto. Gracias a la herencia puede reutilizar los atributos comunes y agregar información específica sin modificar la lógica del sistema.

---

## Principios SOLID aplicados

### SRP (Responsabilidad Única)

Cada clase tiene una única responsabilidad:

- Producto representa productos.
- Bebida representa bebidas.
- Cliente representa clientes.
- Restaurante administra las colecciones.
- main.py controla la interacción con el usuario.

### OCP (Abierto/Cerrado)

La clase Bebida amplía la funcionalidad del sistema mediante herencia sin modificar la clase Producto.

### LSP (Sustitución de Liskov)

Los objetos Bebida pueden almacenarse junto con los objetos Producto y ambos responden correctamente al método `mostrar_informacion()` mediante polimorfismo.

---

## Ejecución

Desde la carpeta del proyecto ejecutar:

```bash
python main.py
```

---

## Reflexión

La programación orientada a objetos permite construir sistemas organizados, reutilizables y fáciles de mantener. La aplicación de los principios SOLID mejora la calidad del código, facilita futuras ampliaciones y evita modificar componentes que ya funcionan correctamente.