# Nivaes.App

Biblioteca .NET con componentes compartidos de aplicación, modelos de datos y un generador de código Roslyn.

[![CI](https://github.com/Nivaes/Nivaes.App/actions/workflows/ci.yaml/badge.svg)](https://github.com/Nivaes/Nivaes.App/actions/workflows/ci.yaml)

## Proyectos

| Proyecto | Descripción |
| --- | --- |
| `Nivaes.App` | Componentes comunes de aplicación: modelos de cuenta, validación, excepciones, eventos débiles e integración con Entity Framework Core. |
| `Nivaes.App.SourceGenerator` | Generador incremental de Roslyn; genera propiedades con notificación de cambios a partir de `[AutoNotify]`. |
| `Nivaes.Extensions.Candidates` | Tipos base de modelo y datos (`Model`, `DataModel`, `Request` y `Result`) usados por la biblioteca. |

## Requisitos

- .NET SDK `11.0.101`; [`global.json`](global.json) permite avanzar a parches posteriores del SDK.

## Compilar y probar

Desde la raíz del repositorio:

```sh
dotnet build Nivaes.App.slnx
dotnet test Nivaes.App.slnx
```

La solución contiene pruebas unitarias de los componentes y del generador de código.

## Estructura

- `Sources/`: bibliotecas y generador.
- `Tests/`: proyectos de pruebas.
- `docs/references.md`: referencias sobre generadores incrementales de Roslyn.

La integración continua se ejecuta mediante GitHub Actions en cambios y solicitudes de incorporación de cambios.


## Integration

![CI](https://github.com/Nivaes/Nivaes.App.Shared/workflows/CI/badge.svg)

![Build Release](https://github.com/Nivaes/Nivaes.App.Shared/workflows/Build%20Release/badge.svg)

![Publish Release](https://github.com/Nivaes/Nivaes.App.Shared/workflows/Publish%20Release/badge.svg)
