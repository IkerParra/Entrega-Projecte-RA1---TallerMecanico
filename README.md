# Taller Mecánico

Aplicación de escritorio Windows Forms (.NET 8) conectada a una API REST con FastAPI.

## Funcionalidades

- Catálogo de repuestos: crear, editar, eliminar, buscar y filtrar.
- Control de inventario: consultar existencias y detectar niveles bajos.
- Órdenes de trabajo: añadir repuestos, calcular importes, registrar órdenes y descontar existencias.
- Informes: consultar órdenes registradas y resumen de facturación del día.
- Persistencia de datos en `TallerMecanicoAPI/datos.json`.

## Requisitos

- Windows y Visual Studio 2022 o posterior con la carga de trabajo de .NET.
- .NET 8 SDK.
- Python 3.10 o posterior.

## Iniciar la API

Abre una terminal dentro de la carpeta `TallerMecanicoAPI` y ejecuta:

```bash
python -m venv venv
```

En Windows PowerShell:

```powershell
.\\venv\\Scripts\\Activate.ps1
```

Instala las dependencias e inicia el servidor:

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

La API estará disponible en `http://127.0.0.1:8000`. La documentación interactiva está en `http://127.0.0.1:8000/docs`.

## Iniciar la aplicación

1. Mantén la API en ejecución.
2. Abre `TallerMecanicoWinForms/TallerMecanico.csproj` con Visual Studio.
3. Ejecuta el proyecto.

La aplicación se conecta por defecto a `http://127.0.0.1:8000`.

## Datos

Los repuestos iniciales se encuentran en `TallerMecanicoAPI/datos.json`. Las órdenes y los cambios de inventario se guardan automáticamente en ese archivo. Haz una copia de seguridad antes de reemplazarlo.
