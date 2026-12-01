# Sistema de búsqueda de predios - Examen Final

Proyecto en C# con Windows Forms y arquitectura MVC, desarrollado según el enunciado del examen.

## Requisitos
- Windows 10/11.
- Visual Studio 2022.
- Carga de trabajo **Desarrollo de escritorio de .NET**.
- SDK de .NET 8.

## Cómo abrir y ejecutar
1. Descomprime la carpeta `Examen_Recursividad_MVC`.
2. Abre `ExamenPredios.sln` con Visual Studio 2022.
3. Si Visual Studio solicita restaurar componentes, acepta.
4. Selecciona el proyecto `ExamenPredios` como proyecto de inicio.
5. Ejecuta con `F5`.
6. Pulsa **Cargar archivo** y selecciona el CSV de predios.

## Archivo de datos incluido
El ZIP incluye `predios.csv`, el archivo de datos que entregaste para el examen. Puedes seleccionarlo desde el botón **Cargar archivo**.

## Formato del CSV
La primera fila debe contener estos encabezados (en este orden o en otro):
`npn,municipio,direccion,ficha`

El programa identifica los campos por el nombre del encabezado. Los registros deben estar separados por comas. El lector también contempla las filas del archivo suministrado donde la dirección contiene comas sin comillas, uniendo esos fragmentos y conservando la última columna como número de ficha.

## Cómo usar la búsqueda
1. Selecciona NPN, Municipio, Dirección o Ficha.
2. Escribe el valor completo o el comienzo del valor.
3. Pulsa **Buscar**.
4. Se muestran todas las coincidencias y el tiempo total del ordenamiento más la búsqueda binaria.
5. Pulsa **Mostrar todos** para volver a visualizar el archivo completo.

## Arquitectura MVC
- **Models:** entidad `Predio` y lectura del CSV.
- **Views:** formulario `MainForm` e interfaz `IMainView`.
- **Controllers:** `PredioController`, que coordina la vista y los servicios.
- **Services:** algoritmos QuickSort y búsqueda binaria.

## Algoritmos
- **QuickSort:** ordena la lista por la columna seleccionada.
- **Búsqueda binaria:** localiza la primera posición posible del criterio. Después recorre únicamente el bloque contiguo de valores que comienzan con ese criterio, para devolver todas las coincidencias parciales.

La medición se inicia antes del ordenamiento y termina después de obtener las coincidencias; por eso el tiempo mostrado incluye ambas operaciones.

## Nota
El proyecto está configurado para `net8.0-windows`. Si tu institución exige otra versión de .NET, cambia el `TargetFramework` del archivo `.csproj` por una versión instalada y compatible en tu Visual Studio.
