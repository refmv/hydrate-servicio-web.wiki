Para comenzar a aportar al repositorio, primero es necesario clonarlo y configurarlo localmente. Para eso, se pueden seguir los pasos de [comenzando con el proyecto](https:). Si ya completó estos pasos, puede continuar con esta guía.

## Estructura del Repositorio

El repositorio contiene dos proyectos de .NET Core (dos directorios con un archivo `*.csproj`): `API` y `Tests`. Además, tiene un tercer directorio, `.github`, que contiene la configuración de GitHub Actions para desplegar el servicio web de forma automática.

El árbol de directorios se ve como el siguiente:

```
hydrate-servicio-web/
├── README.md
└── API/
	├── Startup.cs
        ├── Program.cs
        ├── AppConfig.cs
	├── ServicioHydrate.csproj
	├── appsettings.json
	├── appsettings.Development.json
        ├── .gitignore
	└── Controllers/ (controladores MVC para la API REST)
	└── Models/
		├── ListaPaginada.cs (una colección que soporta paginación)
		├── ... (modelos para entidades de la BD)
		├── DTO/ (objetos de transferencia de datos)
		├── Enums/ (enumeradores comunes)
		└── Datos/ (modelos para entidades de la BD, relacionados con el perfil de un usuario)
	└── Data/
		├── ContextoDbMySQL.cs
		├── ContextoDbSqlite.cs
		├── IServicio(*).cs (interfaces para servicios de acceso a datos)
		└── Repositorio(*).cs (implementaciones de servicios de acceso a datos)
	└── Utils/
		├── morganMiddleware.ts
		├── authMiddleware.ts
		├── logger.ts
		├── userTokens.ts
        └── Migrations/ (código generado para migraciones con ef-core)
		├── MySQL/ (migraciones de MySQL)
		└── SQLite/ (migraciones de SQLite)
        └── ClientApp/
	        ├── package.json
	        ├── package-lock.json
	        ├── .gigignore
	        └── src/
		      ├── index.js
		      ├── App.js
		      ├── api/ (métodos comunes para interactuar con la API REST)
		      ├── components/ (componentes reutilizables de React)
		      ├── Pages/ (las páginas, pantallas o vistas de la app web)
		      ├── utils/ (funciones utilitarias)
		      └── images/ (imágenes)
	        └── public/
		      ├── index.html
		      └── ... (más contenido estático público)
└── Tests/
	├── .gitignore
	├── TestControladorRecursos.cs
	└── Tests.csproj
```

## Ramas Importantes

El repositorio puede tener todas las ramas que sean necesarias, para poder respaldar el trabajo con frecuencia. Sin embargo, tiene dos ramas "especiales": `main` y `desarrollo`. 

La rama `main` es la rama que menos cambios recibe durante el desarrollo. Es actualizada con cada versión estable del proyecto al integrarla con los cambios nuevos de la rama `desarrollo`. A partir de esta rama se hacen los despliegues al servicio de producción en la nube de Azure.

Por su parte, la rama `desarrollo` tiene como fin "recopilar, integrar y probar" los cambios más informales de otras ramas. 

## Contribuir código

El flujo de trabajo para implementar una nueva función, arreglar errores, o hacer refactorizaciones en el proyecto suele seguir los siguientes pasos:

1. Crear una nueva rama local a partir de desarrollo
2. Hacer commits pequeños y frecuentes a la rama creada
3. Si es necesario, subir (push) la rama creada para los cambios al repositorio en GitHub, pero no combinarla con otras ramas.
4. Cuando los cambios han sido terminados y más o menos probados en la rama aparte, hacer un pull request para integrar la rama con la `desarrollo`.
5. Resolver conflictos de merge, probar más a fondo y arreglar bugs en los cambios de desarrollo.
6. Cuando `desarrollo` tenga los cambios requeridos para una versión mayor y hayan sido probados a fondo, abrir un pull request para integrarlos en `main`.
7. Resolver posibles errores en los despliegues de `main`.
8. Repetir

### Formato de commits

Se recomienda escribir commits usando el formato "resumen - contenido":

* Dejar 50 caracteres o menos en la primera línea del mensaje del commit. Intentar resumir lo mejor posible los cambios del commit.
* Describir más a fondo el commit en la segunda parte del mensaje.
* Separar la primera y segunda parte del commit con una línea en blanco.

Por ejemplo:

```bash
El mensaje resumido de cambios

Un ejemplo de como escribir mensajes largos de commit.
Más texto que no es tan importante.
blah blah blah.
```
