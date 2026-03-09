# Sistema de Gestión de Biblioteca Digital

Este proyecto implementa un sistema de gestión de biblioteca digital utilizando **Python y Programación Orientada a Objetos (POO)**.

## Funcionalidades

- Registrar usuarios
- Añadir y eliminar libros
- Prestar libros
- Devolver libros
- Buscar libros por título, autor o categoría
- Mostrar libros prestados a un usuario

## Estructura del sistema

### Clase Libro
Representa un libro con:
- Título
- Autor
- Categoría
- ISBN

Se utiliza una **tupla** para almacenar título y autor.

### Clase Usuario
Representa un usuario con:
- Nombre
- ID único
- Lista de libros prestados

### Clase Biblioteca
Gestiona:
- Libros (diccionario)
- Usuarios (diccionario)
- IDs únicos (conjunto)

## Colecciones utilizadas

- **Listas** → libros prestados
- **Tuplas** → datos inmutables de libros
- **Diccionarios** → almacenamiento de libros por ISBN
- **Conjuntos** → control de IDs únicos

## Autor

Arturo Chalacan
