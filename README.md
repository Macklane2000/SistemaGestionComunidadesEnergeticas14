# Sistema de Gestión de Comunidades Energéticas

## Descripción

Esta aplicación es un sistema de gestión integral diseñado para administrar y optimizar comunidades energéticas. El sistema proporciona herramientas para organizar información, realizar seguimiento de objetivos de energía limpia y promover la transición hacia energías renovables.

## Características Principales

### 🌱 Gestión de Comunidades Energéticas
- Organiza la información de comunidades energéticas de manera estructurada
- Facilita el seguimiento de metas de energía limpia
- Promueve la transición hacia energías renovables

### 💻 Buenas Prácticas de Programación
- **Separación de capas**: Arquitectura clara entre presentación, lógica de negocio y acceso a datos
- **Programación Orientada a Objetos (POO)**: Diseño modular y reutilizable
- **Patrones de diseño**: Implementación de patrones reconocidos de la industria
- **Código limpio**: Siguiendo principios SOLID y mejores prácticas

### 📊 Análisis de Datos
- Permite análisis de datos para la toma de decisiones informadas
- Visualización de métricas de consumo y producción energética
- Reportes y estadísticas para el seguimiento del rendimiento

## Tecnologías Utilizadas

- **Lenguaje**: [Java]
- **Base de datos**: [MySQL]
- **Otras herramientas**: 

## Requisitos del Sistema

```
- Java 17 o superior
- Maven 3.8+
- MySQL/MariaDB
- IntelliJ IDEA Community Edition (recomendado)
- Charset de base de datos: utf8mb4
```

## Instalación

1. Clonar el repositorio:
```bash
git clone https://github.com/Macklane2000/SistemaGestionComunidadesEnergeticas14.git
cd SistemaGestionComunidadesEnergeticas14
```

2. Importar la base de datos:
```bash
El repositorio incluye un archivo SQL con todas las tablas y datos iniciales.
Importarlo en MySQL usando Workbench, phpMyAdmin o consola.
```

3. Configurar la conexion a MySQL:
```bash
String url = "jdbc:mysql://localhost:3306/community_energy_db?useSSL=false&serverTimezone=UTC";
String user = "localhost";
String password = "";

```
4. Compilar el proyecto:
```
mvn clean install
```
5. Ejecutar la aplicación:
```bash
mvn exec:java
```

## Estructura del Proyecto

```
SistemaGestionComunidadesEnergeticas14/
│
├── src/                    # Código fuente
│   ├── presentacion/       # Capa de presentación
│   ├── negocio/           # Lógica de negocio
│   └── datos/             # Acceso a datos
│
├── docs/                   # Documentación
├── tests/                  # Pruebas unitarias
├── config/                 # Archivos de configuración
└── README.md              # Este archivo
```

## Uso

### Funcionalidades Principales

1. **Gestión de Comunidades**
   - Registro de nuevas comunidades energéticas
   - Actualización de información de comunidades existentes
   - Visualización de datos de comunidades

2. **Seguimiento de Metas**
   - Definición de objetivos de energía limpia
   - Monitoreo del progreso hacia las metas
   - Alertas y notificaciones

3. **Análisis y Reportes**
   - Generación de reportes de consumo
   - Análisis de tendencias energéticas
   - Comparativas entre comunidades

## Contribuir

Las contribuciones son bienvenidas. Por favor:

1. Haz fork del proyecto
2. Crea una rama para tu feature (`git checkout -b feature/NuevaCaracteristica`)
3. Realiza tus cambios y haz commit (`git commit -m 'Agregar nueva característica'`)
4. Push a la rama (`git push origin feature/NuevaCaracteristica`)
5. Abre un Pull Request

## Arquitectura y Patrones de Diseño

El sistema implementa los siguientes patrones:

- **MVC (Model-View-Controller)**: Separación clara de responsabilidades
- **Repository Pattern**: Abstracción del acceso a datos
- **Singleton**: Para gestión de conexiones y configuración
- **Factory**: Para creación de objetos complejos
- **Observer**: Para notificaciones y eventos

**Se implementan buenas prácticas como:
- Programación Orientada a Objetos (POO)
- Separación por capas (Modelo, DAO, Aplicación)
- Encapsulamiento y uso de getters & setters
- Diseño modular y escalable

**Mejoras Futuras
- Implementación de interfaz gráfica (GUI o web).
- Dashboard visual con gráficos en tiempo real.
- Conexión a APIs reales de sensores IoT.
- Módulo de autenticación y roles.
- Exportación de reportes en PDF y Excel.
  
## Contacto

- **Desarrolladores**:
- Martha Liliana Sepúlveda Lindarte
- Juan David Díaz Cañas
- Daniela Lozano Vásquez
- Antonio Pulgarín Arango
- Ángel Rolando Rincón Hernández
  
- **Repositorio**: [SistemaGestionComunidadesEnergeticas14](https://github.com/Macklane2000/SistemaGestionComunidadesEnergeticas14)

## Objetivos del Proyecto

Este sistema busca:

✅ Facilitar la gestión eficiente de comunidades energéticas  
✅ Impulsar el uso de energías renovables  
✅ Proporcionar datos para decisiones informadas  
✅ Demostrar buenas prácticas de desarrollo de software  
✅ Contribuir a la transición energética sostenible  

## Roadmap

- [ ] Integración con APIs de proveedores energéticos
- [ ] Dashboard interactivo con visualizaciones avanzadas
- [ ] Aplicación móvil complementaria
- [ ] Sistema de predicción basado en machine learning
- [ ] Módulo de gamificación para incentivar ahorro energético

## Agradecimientos

Gracias a todos los colaboradores y a la comunidad de desarrollo sostenible por su apoyo en este proyecto.

---

**Nota**: Este es un proyecto en desarrollo activo. Se agradecen sugerencias y contribuciones para mejorar el sistema.
