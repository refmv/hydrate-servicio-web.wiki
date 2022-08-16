## Requisitos

Para comenzar a desarrollar este proyecto localmente, es necesario tener instalado:

* Un editor de texto o IDE compatible con .NET y React (Microsoft Visual Studio Code es recomendado)
* Git

Además, es necesario tener Node.Js, NPM y Microsoft .NET instalados y accesibles desde la línea de comandos. Este proyecto ha sido probado con las siguientes versiones de estas dependencias:

* `NodeJs 16.15.0`
* `NPM 6.0.203`
* `.NET 6.x.x >= 6.14.17`

Si durante el proceso de instalación y configuración local del proyecto surge un error relacionado con las versiones de estas dependencias, puedes:
1. Reportar el error de versiones en un [issue](https://github.com/Frozen-Burrito/hydrate-servicio-web/issues).
2. Intentar instalar una versión más nueva o más vieja de la dependencia en tu computadora.

## Obtener el repositorio

Para tener una copia local del repositorio, se puede ejecutar el siguiente comando de git en una terminal:
```bash
git clone https://github.com/Frozen-Burrito/hydrate-servicio-web
```

Esto creará el directorio `hydrate-servicio-web` y clonará el contenido del repositorio en él. Por defecto, el repositorio clonado solo tendrá la rama `main`. Para clonar y poder contribuir a otras ramas, se pueden usar los comandos:

```bash
git checkout -b <nueva-rama-local>
git branch -u origin/<rama-remota>
```

O, lo que es lo mismo:

```bash
git checkout <rama-remota>
```

## Configurar el entorno

Una vez que haya sido creado el repositorio local, es necesario instalar las dependencias del servicio web usando .NET y las de la aplicación web, usando NPM. Para hacer esto, se pueden ejecutar los siguientes comandos desde el directorio `API/`:

```bash
dotnet restore
dotnet build
```

## Ejecutar el servicio web

Para ejecutar el servicio web en un entorno de desarrollo, se usa el comando:

```bash
dotnet run
``` 


> Algunas versiones del proyecto producen el mensaje de error `"Unhandled exception. System.AggregateException: Some services are not able to be constructed"` al ejecutar `dotnet run`. Esto suele suceder cuando el proyecto se ejecuta en modo "desarrollo", pero los servicios están configurados para usar MySQL (el motor de BD para entornos de producción). Favor de revisar el [proceso de migración y uso de bases de datos]() para más información y posibles soluciones. 


Si solo es necesario ejecutar la aplicación web (aunque esto es poco común), se puede usar:

```bash
cd ./API/ClientApp/
npm start
```

Finalmente, el  servicio web estará disponible en `https://localhost:5000`. Puede navegarse a esta url en el navegador web para acceder a la aplicación web del frontend. Se puede acceder directamente a la API REST desde la URL `https://localhost:5000/api/v1`
