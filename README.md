# Call Center - Gestión de incidencias

Trabajo Práctico Integrador de **Programación 3**.

Aplicación web para registrar y dar seguimiento a los reclamos de los clientes de un call center. Cada reclamo es una **incidencia** que atraviesa una serie de estados hasta cerrarse y que **nunca se borra**: todos sus cambios quedan registrados en un historial y el cliente recibe un mail cuando su incidencia cambia de estado.

> **Integrantes:** Florencia Rodriguez, Ezequiel Pistone y Alejandro Ponce
> **Comisión / Año:** Programacion 3
> **Docente:** Maximiliano Sar Fernández, Regina Laurentino, Javier Agustin Larroca y Gonzalo Ligero

---

## Capturas de pantalla

### Inicio de sesión

![Pantalla de inicio de sesión](login.png)

### Pantalla principal

![Pantalla principal](principal.png)

---

## Tecnologías

| Componente | Tecnología |
|---|---|
| Lenguaje y plataforma | C# - ASP.NET Web Forms - .NET Framework 4.8 |
| Base de datos | SQL Server (Express o instancia local) |
| Acceso a datos | ADO.NET (`System.Data.SqlClient`) |
| Interfaz | Bootstrap 5 |
| Envío de mails | `System.Net.Mail` (SMTP) |
| Entorno de desarrollo | Visual Studio 2022 |

---

## Arquitectura

La solución `CallCenter.slnx` está organizada en **4 proyectos, uno por capa**:

| Proyecto | Responsabilidad | Referencia a |
|---|---|---|
| **Dominio** | Clases del modelo (solo propiedades) y enums | - |
| **Datos** | `AccesoDatos`: abre la conexión, ejecuta consultas y procedimientos almacenados | Dominio |
| **Negocio** | Clases `XxxNegocio` con la lógica y las reglas del sistema | Dominio, Datos |
| **CallCenterWeb** | Páginas `.aspx`, menú (`Site.Master`) y `Web.config` | Dominio, Negocio |

**Flujo de una pantalla:**

```
Página .aspx  ->  Clase de Negocio  ->  AccesoDatos  ->  SP / consulta en SQL Server
     ^                                                            |
     +-------------  objetos de Dominio  <-- Negocio arma --------+
```

**Regla de diseño:** la base de datos solo contiene tablas, una vista y procedimientos almacenados simples (consultas, inserts y updates). **Toda la lógica del sistema está en la capa Negocio.**

### Clases principales

| Proyecto | Clases |
|---|---|
| Dominio | `Cliente`, `Usuario`, `TipoIncidencia`, `Prioridad`, `Incidencia`, `HistorialIncidencia`, `SolicitudReapertura`; enums `Perfil`, `EstadoIncidencia`, `EstadoSolicitud` (con los mismos IDs que las tablas) |
| Datos | `AccesoDatos` (`SetearProcedimiento`, `SetearConsulta`, `SetearParametro`, `EjecutarLectura`, `EjecutarAccion`, `CerrarConexion`) |
| Negocio | `ClienteNegocio`, `UsuarioNegocio`, `TipoIncidenciaNegocio`, `PrioridadNegocio`, `IncidenciaNegocio`, `HistorialNegocio`, `SolicitudReaperturaNegocio`, `NotificacionNegocio`, `EmailService` |

---

## Funcionalidades

### Perfiles de usuario

| Perfil | Qué ve | Qué puede hacer |
|---|---|---|
| **Administrador** | Todo | Lo mismo que el supervisor, más el ABM de usuarios, tipos de incidencia y prioridades |
| **Telefonista** | Solo las incidencias asignadas a él | ABM de clientes, alta de incidencias, modificar, resolver, cerrar y solicitar reapertura |
| **Supervisor** | Todas las incidencias | Reasignar, aprobar o rechazar reaperturas, y todo lo del telefonista |

### Pantallas

| Pantalla | Descripción |
|---|---|
| `Login.aspx` | Inicio de sesión con usuario y clave |
| `Default.aspx` | Inicio: resumen y accesos rápidos |
| `Clientes.aspx` / `ClienteForm.aspx` | Listado con buscador, alta, edición y baja lógica de clientes |
| `Incidencias.aspx` | Listado con filtros por número, estado, tipo y prioridad |
| `IncidenciaForm.aspx` | Alta y detalle de una incidencia: Resolver, Cerrar, Reasignar, Solicitar reapertura e historial de cambios |
| `Reaperturas.aspx` | Bandeja del supervisor para aprobar o rechazar solicitudes de reapertura |
| `Usuarios.aspx` / `UsuarioForm.aspx` | ABM de usuarios (administrador) |
| `TiposIncidencia.aspx` / `TipoIncidenciaForm.aspx` | ABM de tipos de incidencia (administrador) |
| `Prioridades.aspx` / `PrioridadForm.aspx` | ABM de prioridades (administrador) |

### Estados de una incidencia

| ID | Estado |
|---|---|
| 1 | Abierto |
| 2 | Asignado |
| 3 | En análisis |
| 4 | Resuelto |
| 5 | Reabierto |
| 6 | Cerrado |

Los estados **nunca se cambian a mano**: cada acción del sistema modifica el estado automáticamente.

### Reglas de negocio

1. **Alta:** se carga cliente, tipo, prioridad y problemática. La incidencia queda en *Abierto* y asignada al usuario que la creó.
2. **Modificar:** si está en *Abierto* o *Asignado*, al modificarla pasa a *En análisis*.
3. **Reasignar** (supervisor): se puede en cualquier estado menos *Cerrado*. Pasa a *Asignado*.
4. **Resolver:** requiere un comentario de respuesta. Pasa a *Resuelto* y guarda la fecha de resolución.
5. **Cerrar:** se puede desde cualquier estado y el comentario de cierre es obligatorio. Pasa a *Cerrado* y guarda la fecha de cierre.
6. **Reabrir** (misma incidencia, mismo número):
   - El telefonista solicita la reapertura con un motivo. Solo es posible si la incidencia está *Resuelta* o *Cerrada*.
   - La solicitud queda *Pendiente* en la bandeja del supervisor.
   - Si el supervisor **aprueba**, la incidencia pasa a *Reabierto*.
   - Si **rechaza**, la incidencia queda igual y el motivo queda en el historial.
7. **Historial:** cada cambio de estado guarda fecha, usuario, estado anterior, estado nuevo y comentario en `HistorialIncidencias`.
8. **Sin borrado:** las incidencias no se borran nunca. Clientes, usuarios, tipos y prioridades se dan de baja con `Activo = 0`.

### Notificaciones por mail

Cuando el estado de una incidencia cambia, el sistema envía un mail al email del cliente con el número de incidencia, el nuevo estado y el comentario correspondiente (respuesta o cierre). Además, la pantalla muestra un aviso confirmando si el mail se envió. Un problema con el envío **no deshace** el cambio de estado.

---

## Base de datos

Base `CALLCENTER_DB`, con 10 tablas, una vista y procedimientos almacenados.

| Tabla | Descripción |
|---|---|
| `Perfiles`, `EstadosIncidencia`, `EstadosSolicitud` | Valores fijos, con los mismos IDs que los enums de C# |
| `Usuarios` | Usuarios del sistema (`NombreUsuario` único) |
| `Clientes` | Clientes (`DNI` único, `Telefono` opcional, `FechaAlta`) |
| `TiposIncidencia`, `Prioridades` | Administrables por el administrador |
| `Incidencias` | Reclamos; fechas de resolución y cierre en `NULL` hasta que ocurran |
| `HistorialIncidencias` | Un registro por cada cambio |
| `SolicitudesReapertura` | Pedidos de reapertura (arrancan en *Pendiente*) |

La vista `VW_Incidencias` reúne cada incidencia con los nombres de cliente, tipo, prioridad, estado y usuarios.

---

## Cómo ejecutar el proyecto

### Requisitos

- Visual Studio 2022 con la carga de trabajo **Desarrollo de ASP.NET y web**
- .NET Framework 4.8
- SQL Server (Express o instancia local) y SQL Server Management Studio (SSMS)

### 1. Crear la base de datos

1. Abrir `sql/CALLCENTER_DB.sql` en SSMS, conectado a tu instancia.
2. Ejecutarlo completo (F5).

El script **borra y recrea** `CALLCENTER_DB` con todas las tablas, la vista, los procedimientos almacenados y datos de prueba. Se puede volver a ejecutar cuando se quiera dejar la base en su estado inicial.

### 2. Verificar la cadena de conexión

En `CallCenterWeb/Web.config` hay dos cadenas. `AccesoDatos` prueba la primera y, si no logra conectarse, usa la segunda:

| Nombre | Servidor |
|---|---|
| `CallCenterDB` | `localhost\SQLEXPRESS` |
| `CallCenterDBLocal` | `localhost` |

Si tu instancia tiene otro nombre, modificá la cadena correspondiente.

### 3. Configurar el envío de mails

El envío usa el bloque `<system.net><mailSettings>` del `Web.config`. Para probar sin enviar mails reales se recomienda una bandeja de pruebas como [Mailtrap](https://mailtrap.io) (*Email Testing*):

```xml
<system.net>
  <mailSettings>
    <smtp deliveryMethod="Network" from="callcenter@callcenter.test">
      <network host="HOST_SMTP" port="PUERTO"
               userName="USUARIO_SMTP" password="CLAVE_SMTP" enableSsl="true" />
    </smtp>
  </mailSettings>
</system.net>
```

Los datos de host, puerto, usuario y clave se copian de la configuración SMTP de la bandeja. Con Mailtrap los mails **no llegan a ninguna casilla real**: se ven en la bandeja web.

> No subir credenciales personales al repositorio.

Si el envío falla, el cambio de estado igualmente se guarda y la pantalla lo informa.

### 4. Ejecutar

Abrir `CallCenter.slnx` en Visual Studio, establecer **CallCenterWeb** como proyecto de inicio y presionar **F5**.

---

## Usuarios de prueba

Cargados por el script de la base:

| Usuario | Clave | Perfil |
|---|---|---|
| `admin` | `ADMIN123` | Administrador |
| `supervisor1` | `SUPER123` | Supervisor |
| `supervisor2` | `SUPER123` | Supervisor |
| `telefonista1` | `TELEFON123` | Telefonista |
| `telefonista2` | `TELEFON123` | Telefonista |
| `telefonista3` | `TELEFON123` | Telefonista |
| `telefonista4` | `TELEFON123` | Telefonista |

---

## Estructura del repositorio

```
CallCenter.slnx
|-- CallCenterWeb/     Páginas .aspx, Site.Master, Web.config
|-- Datos/             AccesoDatos
|-- Dominio/           Clases del modelo y enums
|-- Negocio/           Lógica y reglas del sistema
|-- docs/              Capturas de pantalla
|-- sql/
|   `-- CALLCENTER_DB.sql   Script de la base con datos de prueba
`-- README.md
```
