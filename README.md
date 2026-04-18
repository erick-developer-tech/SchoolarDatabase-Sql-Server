🎓 **Sistema de Gestión Escolar - Data Warehouse Project**

Este repositorio contiene un script completo de SQL Server diseñado para la creación, estructura y carga de datos de un ecosistema educativo integral. Es un recurso ideal para quienes buscan una base de datos robusta para pruebas de desarrollo o análisis.

🚀 **Versatilidad y Usos del Proyecto**

Este proyecto fue diseñado pensando en la flexibilidad, permitiendo ser utilizado como:
Base para procesos ETL: Ideal para practicar la extracción, transformación y carga de datos hacia un Data Warehouse o Data Lake.
Backend para Sistemas de Información: Estructura lista para conectar con aplicaciones en .NET, Python, Java o cualquier lenguaje.
Entorno de Pruebas SQL: Perfecto para practicar consultas complejas, optimización de índices y manejo de transacciones.
Proyectos de BI: Base sólida para crear tableros en Power BI, Tableau o Grafana.

📊 **Características del Conjunto de Datos**

Arquitectura Multidisciplinaria: Incluye 4 facultades (TI, Negocios, Salud y Artes) con 80 materias únicas.
Volumetría de Datos: +8,000 registros de rendimiento académico (Calificaciones y Asistencia).

⚠️ Nota Importante sobre los Datos: Todos los registros de alumnos, maestros y calificaciones incluidos en este script son generados de forma sintética (no reales). Han sido creados con fines educativos y de prueba para garantizar la privacidad y la seguridad, manteniendo la coherencia lógica para el análisis.

🛠️ **Estructura de la Base de Datos**

El sistema utiliza una arquitectura relacional normalizada que facilita el cruce de información:
Catálogos: Especialidades, Maestros, Alumnos y Materias.
Operativa: Grupos e Inscripciones (Relación N:N).
Hechos (Fact Tables): Calificaciones (Escala 0-100 con soporte Unicode) y Asistencia.

📥 **Instalación**

Descarga el archivo SistemaEscolar_Full.sql.
Ejecútalo en tu instancia de SQL Server Management Studio (SSMS).
El script creará la base de datos, todas las tablas y realizará la carga masiva de datos automáticamente.

⚖️ **Licencia y Uso**

Este proyecto es de uso libre. Puedes modificarlo, distribuirlo y utilizarlo para cualquier fin académico o profesional.
