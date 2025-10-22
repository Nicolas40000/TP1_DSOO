#  Proyecto Biblioteca "Grupo 5"

##  Descripción General

Este proyecto implementa un **sistema de gestión de biblioteca** en C#, donde se administran **libros** y **lectores registrados**.  
Permite realizar **altas, búsquedas, préstamos y eliminaciones** de libros, asegurando que los préstamos cumplan con las reglas establecidas (máximo 3 libros por lector).

##  Estructura del Proyecto

El proyecto sigue un diseño **orientado a objetos (POO)** y está organizado en las siguientes clases dentro del espacio de nombres `BibliotecaApp.Model`:


###  Clase `Libro`
Representa un libro dentro de la biblioteca.

**Atributos principales:**
- `Titulo` (string)  
- `Autor` (string)  
- `Editorial` (string)

---

###  Clase `Lector`
Representa un lector registrado en la biblioteca.

**Atributos:**
- `Nombre` (string)  
- `Dni` (string)  
- `Prestamos` (`List<Libro>`)

**Restricciones:**
- Cada lector puede tener un máximo de **3 préstamos activos**.

###  Clase `Biblioteca`
Es la clase principal que gestiona las operaciones de la biblioteca.

**Atributos:**
- `List<Libro> Libros`
- `List<Lector> Lectores`

**Métodos principales:**

| Método                                                        |                                     Descripción                                            |
|---------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| `AgregarLibro(string titulo, string autor, string editorial)` | Agrega un nuevo libro a la biblioteca.                                                     |
|      `ListarLibros()`                                         | Muestra por consola todos los libros disponibles.                                          |
| `BuscarLibro(string titulo)`                                  | Busca un libro en la biblioteca por su título.                                             |
| `EliminarLibro(string titulo)`                                | Elimina un libro de la colección de la biblioteca.                                         |
| `AltaLector(string nombre, string dni)`                       | Registra un lector nuevo en la biblioteca si no existe.                                    |
| `BuscarLector(string dni)`                                    | Busca un lector existente según su DNI.                                                    |
| `PrestarLibro(string titulo, string dni)`                     | Gestiona el préstamo de un libro a un lector, aplicando las validaciones correspondientes. |

---

##  Lógica del Método `PrestarLibro`

El método `PrestarLibro` de la clase **Biblioteca** devuelve un mensaje con el resultado de la operación, según los siguientes casos:

| Situación                                       | Resultado                       |
|-------------------------------------------------|---------------------------------|
| ✅ El libro existe y el lector puede retirarlo  |     `"PRESTAMO EXITOSO"`       |
| ❌ El libro no se encuentra en la colección     |     `"LIBRO INEXISTENTE"`      |
| ⚠️ El lector ya alcanzó el tope de 3 préstamos  | `"TOPE DE PRESTAMO ALCANZADO"` |
| 🚫 El lector no está registrado                 |     `"LECTOR INEXISTENTE"`     |

---

##  Flujo del Programa (Main)

El archivo principal (`Program.cs`) ejecuta una **serie guiada de pruebas automáticas y manuales** para demostrar las funcionalidades del sistema.

### Secuencia de ejecución:

1. **Inicialización de la Biblioteca**
   - Se crea una instancia de la clase `Biblioteca`.
   - Se muestra el mensaje de bienvenida y se espera una tecla para continuar.

2. **Carga inicial de libros**
   - Se agregan varios libros de ejemplo mediante el método `AgregarLibro`.
   - Luego se listan para verificar la carga.

3. **Búsqueda de libros**
   - Se prueba el método `BuscarLibro` con un ejemplo predefinido y otro ingresado por el usuario.
   - Si el libro no existe, se muestra el mensaje “LIBRO NO ENCONTRADO”.

4. **Registro de lectores**
   - Se agregan lectores mediante `AltaLector`.
   - Se muestra la búsqueda de un lector mediante su DNI con `BuscarLector`.

5. **Préstamos de libros**
   - Se realizan varios préstamos válidos.
   - Se prueban los tres casos de error posibles:
     - Libro inexistente.
     - Lector inexistente.
     - Tope de préstamo alcanzado.

6. **Eliminación de libros**
   - Se prueba el método `EliminarLibro` y se muestra el estado de la biblioteca antes y después de la eliminación.

7. **Finalización**
   - Se muestra el mensaje de cierre: “MUCHAS GRACIAS”.

---

##  Diagrama UML Conceptual
+--------------------+
|     Biblioteca     |
+--------------------+
| libros             |
| lectores           |
+--------------------+
| altaLector()       |
| prestarLibro()     |
| listarLibros()     |
+--------------------+
         |
         | contiene
         |
         v
+--------------------+
|       Libro        |
+--------------------+
| titulo             |
| autor              |
| editorial          |
+--------------------+

         ^
         |
         | tiene en préstamo
         |
+--------------------+
|       Lector       |
+--------------------+
| nombre             |
| dni                |
| prestamos (0..3)   |
+--------------------+


Estructura del proyecto:

/BibliotecaApp
├── /Model
│   ├── Biblioteca.cs
│   ├── Lector.cs
│   └── Libro.cs
└── Program.cs
