# RetailPro — Análisis de Ventas (`curso-data-analyst-`)

Proyecto final del curso de Data Analyst desarrollado por **Nadia Cajal** (Comisión 91080).

## Descripción del proyecto
RetailPro es una distribuidora de tecnología que necesita entender por qué cayeron sus ventas. Este repositorio documenta el flujo completo de análisis de datos: desde la creación de la base de datos relacional (`Ventas_Tech_DB`) y la exploración mediante consultas SQL de negocio, hasta el proceso de limpieza ETL, el modelado en estrella y el cálculo de métricas en Power BI para respaldar la toma de decisiones comerciales.

## Herramientas utilizadas
- **SQL Server 2025 Express** — Motor de base de datos relacional.
- **SQL Server Management Studio (SSMS)** — Entorno de administración y ejecución de consultas SQL.
- **Power BI Desktop** — Transformación de datos (Power Query y lenguaje M), modelado dimensional y cálculos analíticos (DAX).
- **GitHub** — Control de versiones y documentación del proyecto.

## Estructura del repositorio
```
curso-data-analyst-/
├── Modulo_3/
│   └── ventas_tech_db.sql            # Creación de Ventas_Tech_DB (4 tablas) y carga de datos de prueba
├── RetailPro/
│   ├── m4_consultas_negocio.sql      # Resumen mensual, ranking de productos, clientes recurrentes y productos sobre/bajo el promedio
│   ├── m5_consultas_joins.sql        # Consultas relacionales con JOINs y UNION ALL
│   ├── Pipeline_ETL_Cajal_Nadia.pbix # Limpieza y transformación de datos con Power Query
│   └── Cajal_Nadia_Checkpoint2.pbix  # Modelo estrella con tabla calendario y medidas DAX
└── README.md
```

## Cómo ejecutar los scripts SQL paso a paso
1. Clonar o descargar el repositorio:
   ```
   git clone https://github.com/NadiaC6/curso-data-analyst-.git
   ```
2. Abrir **SQL Server Management Studio (SSMS)** y conectarse con estos datos:
   - **Nombre del servidor:** `localhost\SQLEXPRESS02` (o el nombre de tu instancia de SQL Server Express).
   - **Autenticación:** Autenticación de Windows.
   - Tildar **"Certificado de servidor de confianza"**; si no se tilda, la conexión da error.
3. Crear la base de datos y cargar los datos de prueba:
   - Abrir el archivo `Modulo_3/ventas_tech_db.sql` (`Archivo` → `Abrir` → `Archivo...`).
   - Ejecutar el script completo (`F5` o botón **Ejecutar**).
   - Verificar en el Explorador de objetos (clic derecho → **Actualizar**) que aparezca la base `Ventas_Tech_DB` con las tablas `categorias`, `clientes`, `productos` y `ventas`.
4. Ejecutar las consultas de negocio:
   - Seleccionar la base `Ventas_Tech_DB` en el desplegable superior de SSMS.
   - Abrir `RetailPro/m4_consultas_negocio.sql` y ejecutarlo (`F5`).
5. Ejecutar las consultas con JOINs y UNION ALL:
   - Abrir `RetailPro/m5_consultas_joins.sql` y ejecutarlo (`F5`) para obtener las consultas combinadas.

## Archivos de Power BI
- Los archivos `.pbix` se construyeron a partir del archivo de Excel **Pipeline_ETL_Dataset.xlsx** provisto por el curso, no desde la base `Ventas_Tech_DB`.
- Los datos ya están cargados dentro de cada `.pbix`, así que se pueden abrir y explorar directamente con Power BI Desktop.
- Para **actualizar** los datos, hay que tener el Excel y cambiar su ubicación en Power BI: **Transformar datos → Configuración de origen de datos → Cambiar origen**.

## Autora
Nadia Cajal — Comisión 91080
Curso de Data Analyst
