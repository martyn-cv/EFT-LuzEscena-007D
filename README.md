EFT-LuzEscena-007D

Sección: 007D

Integrantes: 
Martin Contreras
Johan Escobedo

 EFT-LuzEscena-007D

Sección: 007D

Integrantes: Martin Contreras, Johan Escobedo

Caso 18 · LuzEscena 

## ¿Qué hace la aplicación?

LuzEscena es una aplicación de escritorio para gestionar solicitudes de iluminación para eventos. Permite registrar solicitudes de tipo **FocoLED** y **Proyector**, asociarlas a un **Organizador**, calcular su valor y guardar todo en una base de datos MySQL.

## Funciones

- **Registrar** una solicitud: se elige el tipo, se ingresan código (`LUZ-0001`), descripción y jornadas, y se selecciona un organizador existente o se registra uno nuevo (`ENT-0001`, nombre y correo). Toda solicitud nueva parte en estado **Pendiente**.
- **Campos según el tipo**: al elegir FocoLED se habilitan potencia y montaje; al elegir Proyector, resolución y soporte.
- **Listar** las solicitudes en una tabla con ID, código, tipo, organizador, estado y valor calculado.
- **Buscar** en tiempo real por código o por nombre del organizador.
- **Editar** al seleccionar una fila: el formulario se carga con sus datos y el código queda bloqueado. Se puede cambiar el estado (Pendiente, En proceso, Finalizada) o cancelar la edición.
- **Eliminar** la solicitud seleccionada, previa confirmación.
- **Validaciones**: código con formato correcto y no repetido, jornadas entre 1 y 100, potencia entre 1 y 500 W, correo con `@` y `.`, campos obligatorios.

## Cálculo del valor

Tipo Fórmula Ejemplo

 FocoLED | jornadas × watts × tarifa ($50 básico / $150 reforzado) | LUZ-0001: 2 × 10 × 150 = **$3.000** |
 Proyector | jornadas × (tarifa resolución + recargo soporte); HD $2.000, Full HD $3.500, mesa $0, trípode $500 | LUZ-0002: 3 × (3.500 + 500) = **$12.000** |

## Variantes asignadas

- **R2**: máximo 5 solicitudes por organizador. Al editar, el límite se revisa solo si se cambia el organizador.
- **I2**: cada estado tiene un color distinto en las filas de la tabla (Pendiente amarillo, En proceso celeste, Finalizada verde).



src/main/java/com/example/eftluzescenaapp007d/
├── HelloApplication.java      → inicia la app y carga la vista
├── Launcher.java              → clase main
├── controller/EscenaController.java
├── dao/
│   ├── EscenaDao.java         → interfaz DAO
│   ├── EscenaDaoMysql.java    → implementación con MySQL (PreparedStatement)
│   └── PersistenciaException.java
├── database/
│   ├── DatabaseConnection.java
│   └── TestConexion.java
└── model/
    ├── Resumible.java         → interfaz de negocio
    ├── ReservaIluminacion.java → clase abstracta
    ├── FocoLED.java
    ├── Proyector.java
    └── Organizador.java
src/main/resources/com/example/eftluzescenaapp007d/
├── hello-view.fxml
└── styles.css
sql/
├── 01_crear_bd_y_datos.sql
└── 02_consultas_verificacion.sql
```

 Cómo ejecutar

1. Iniciar MySQL desde XAMPP.
2. Ejecutar `sql/01_crear_bd_y_datos.sql` (crea la base `luzescena` con datos de prueba).
3. Revisar usuario y clave en `database/DatabaseConnection.java` (por defecto `root` sin clave).
4. Abrir el proyecto en IntelliJ como proyecto Maven y esperar que descargue las dependencias.
5. Ejecutar `TestConexion` para probar la conexión y luego `Launcher` para abrir la aplicación.
