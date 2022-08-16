Actualmente, el proyecto usa dos motores distintos de base de datos dependiendo del entorno de ejecución:
1. **MySQL**, si el proyecto es ejecutado en modo de producción.
2. **SQLite**, si se ejecuta en cualquier otro entorno (desarrollo, "staging", etc.)

> **IMPORTANTE**: debido a los problemas que da el usar dos motores similares (relacionales) pero al mismo tiempo distintos, en un futuro cercano se modificará el proyecto para usar únicamente MySQL, independientemente del entorno.

## ¿Cómo son usadas las bases de datos en el proyecto?

El proyecto accede a la base de datos y modifica su información por medio de Entity Framework Core (EF Core). EF Core realiza transacciones usando un Contexto de Base de Datos (cualquier clase que herede de la clase `DbContext`). El proyecto tiene dos clases de este tipo: `ContextoDbMySQL` y `ContextoDBSqlite`. Estas dos clases usan a `DbSet` para describir las colecciones de datos que representan los registros de cada tabla en una BD relacional. Cada `DbSet` especifica el tipo de entidad que contendrá.

Por ejemplo, esta línea de la clase `ContextoDbMySQL` especifica un conjunto de entidades de tipo `Usuario`, que en la base de datos corresponde a los registros de la tabla `"Usuarios"`:

```c#
// Colección de entidades de Usuario.
public DbSet<Usuario> Usuarios { get; set; }
```

El segundo aspecto importante de las clases que heredan a `DbContext` es la sobreescritura de su método protegido `OnModelCreating()`:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder) 
{
    modelBuilder.Entity<Usuario>()
        .Property(u => u.Id)
        .HasColumnType("char(36)");

    // ...
}
```

EF Core invoca este método para configurar atributos de las entidades (como llaves primarias, valores por defecto, tipos de dato específicos) usando la "Fluent API" de EF-Core. Las entidades también pueden ser configuradas usando anotaciones directamente en la clase de la entidad. Este proyecto usa una combinación de ambas técnicas.

## Requisitos

Para seguir los pasos descritos en este documento, es necesario tener instaladas las herramientas de EF-Core. Pueden ser instaladas según el entorno de desarrollo usado:

* [Visual Studio](https://docs.microsoft.com/en-us/ef/core/cli/powershell)
* [Otros (incluyendo Visual Studio Code)](https://docs.microsoft.com/en-us/ef/core/cli/dotnet)

Una vez instaladas las herramientas, puedes continuar con las siguientes secciones.

## Configuración inicial

Una vez instalado el proyecto, es necesario configurar la base de datos local para que el servicio web funcione. Esta configuración varía según el motor de base de datos usado.

### Usando SQLite (actual)

En este caso, solo es necesario ejecutar la migración más reciente para la base de datos en SQLite. Se puede hacer esto usando el siguiente comando:

```bash
dotnet ef database update --context ContextoDbSqlite
```

> La compilación (build) del proyecto debe ser exitosa para que este comando funcione. Esto implica que el proyecto no debe tener errores.

La migración creará el archivo `./API/db_desarrollo.db`. Este es el archivo que contendrá todos los datos y que puede ser examinado con herramientas como SqliteDB Browser. Si hay algún error de conexión, se puede verificar el string de conexión usado para la propiedad "Data Source" por la clase `Startup`:

```c#
services.AddDbContext<ContextoDBSqlite>(options => 
    options.UseSqlite("Data Source=db_desarrollo.db"));
```

### Usando MySQL (próximas versiones)

Para usar MySQL localmente (todavía no es soportado), debe haber una instancia de MySQL activa en el sistema local. Se puede usar MySQL localmente con software como [XAMPP](https://www.apachefriends.org/download.html), [Laragon](https://laragon.org/) o alguna otra opción local o hosteada.

Es necesario obtener el string de conexión a la base de datos deseada. Este puede tener una forma parecida a `"server=127.0.0.1;uid=root;pwd=12345;database=test"`. 

Luego, es necesario usar el string de conexión para especificar el valor del atributo `"DbDesarrollo"` en la sección `"ConnectionStrings"` del archivo `"appsettings.Development.json"`. 

Una vez hecho esto, solo falta aplicar la migración más reciente a la base de datos para que sea compatible con la versión del proyecto:

```bash
dotnet ef database update --context ContextoDbMySQL
```

## Crear y aplicar migraciones

Aunque es poco frecuente, a veces implementar nuevas funciones o refactorizar funciones existentes requiere cambios en el **esquema** de la base de datos. Por ejemplo, si una nueva versión del servicio web necesita almacenar datos de notificaciones pero no existe una tabla para eso en la base de datos, es necesario modificar el **esquema**. En general, una actualización de esquema es necesaria si se modifican los atributos de las clases en el namespace `ServicioHydrate.Modelos`. 

Si ya se revisaron los cambios en el código y se actualizaron los diagramas de la BD, el siguiente paso es actualizar la estructura de la base de datos en sí. El proceso de actualizar el esquema de la base de datos se conoce como **migración**. Una migración puede ser aplicada a la base de datos (un "upgrade") o revertida (un "downgrade"). 

### Ejemplo

Supongamos que un cambio en el proyecto implica agregar el atributo `saborDeHeladoFavorito` a la clase `Usuario`. La clase `Usuario` ya está asociada con una tabla existente en la BD, llamada `datos_de_usuarios`. Para agregar la columna necesaria a la BD, se puede crear una migración que ejecute la siguiente sentencia SQL:

```sql
ALTER TABLE datos_de_usuarios
ADD sabor_helado_favorito VARCHAR(32) NOT NULL;
```

> NOTA: Las migraciones con EF-Core son generadas de forma automática usando las herramientas de EF-Core. No hace falta escribir nada de SQL.

Ya creada la migración, puede ser aplicada a la base de datos. Esto es lo que ejecutaría el SQL en sí y haría que la BD tenga la nueva columna. Si el cambio no es el esperado o deja de ser necesario, una migración siempre puede ser revertida. En este ejemplo, revertir la migración ejecutaría SQL que eliminara la columna `sabor_helado_favorito` de la tabla de usuarios.

Usualmente, no hay mucho riesgo en aplicar migraciones a una base de datos local. Los datos son "de relleno", siempre puede recrearse la BD y no afecta el servicio a usuarios. Por otro lado, las migraciones a bases de datos de producción deben ser aplicadas con extremo cuidado, porque los errores en este tipo de procesos son más serios. Sin embargo, para este proyecto no es obligatoria esta filosofía.

> NOTA: Sin importar el entorno, el sistema debe ser capaz de conectarse con éxito a la BD para poder crear, aplicar y administrar migraciones.

Para conocer más sobre migraciones en EF-Core 6, puedes visitar la sección [administrando esquemas de base de datos](https://docs.microsoft.com/en-us/ef/core/managing-schemas/).

### Migraciones locales

Para crear una migración a partir de cambios en el código fuente, se usa el comando:

```bash
dotnet ef migrations add <nombre-de-la-migracion> --context ContextoDbMySQL
```

Si este comando es exitoso, la migración debería ser creada en el directorio `Migrations/MySQL/`. Tras crear la migración, esta puede ser aplicada a la base de datos usando:

```bash
dotnet ef database update --context ContextoDbMySQL
```

Esto aplica la migración más reciente a la BD.

### Migrar la base de datos de producción

Si se hacen migraciones en la BD local y los cambios son aceptados, probados y postulados para despliegue, será necesario aplicar las mismas migraciones a la base de datos del entorno de producción. Para hacer esto, deben seguirse los siguientes pasos:

1. Pegar el string de conexión de la BD de producción en el atributo `DbPrincipal` del archivo `appsettings.json`.
2. Ejecutar, en el directorio `API/`, el comando `$Env:ASPNETCORE_ENVIRONMENT = "production"` (en powershell, el comando varía para bash y cmd).
3. Actualizar la dirección IP en las reglas de whitelist del firewall del despliegue en Azure.
4. Aplicar las migraciones necesarias usando `dotnet ef database update ...`
5. Eliminar el string de conexión pegado con anterioridad en `appsettings.json`
6. Cambiar el entorno a desarrollo nuevamente ejecutando en el directorio `API/` el comando `$Env:ASPNETCORE_ENVIRONMENT = "development"` (en powershell, el comando varía para bash y cmd).

> NOTA: Es importante no dejar el string de conexión en el archivo `appsettings.json`, porque puede ser subido a GitHub y quedar accesible a todo el mundo. Si pasa esto, hace falta regenerar el string de conexión lo antes posible.

## Recursos Útiles

* [Documentación de EF-Core](https://docs.microsoft.com/en-us/ef/core/)
* [Manual de Referencia de MySQL](https://dev.mysql.com/doc/refman/5.7/en/)