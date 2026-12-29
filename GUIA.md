# PlantillaHex

## Qué hace

Plantilla de API en .NET con arquitectura hexagonal (dominio, aplicaciones, datos y API), con un CRUD de productos de ejemplo.

## Qué se necesita

- SDK de .NET (el proyecto apunta a .NET 5, ya sin soporte; instala su runtime o cambia el `TargetFramework`)
- SQL Server

## Cómo correrlo

Configura la conexión a SQL Server en el código o en `appsettings.json` y ejecuta:

```powershell
dotnet restore
dotnet run --project ExampleHex.Infraestructura.API
```

Documentación de la API en `/swagger`.

---

_Guía escrita a partir de la lectura del código. Los pasos no se han probado._
