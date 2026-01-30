# 🏥 Voll.med - API REST

![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=java)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.9-brightgreen?style=for-the-badge&logo=spring)
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue?style=for-the-badge&logo=mysql)
![Maven](https://img.shields.io/badge/Maven-4.0.0-red?style=for-the-badge&logo=apache-maven)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/spring/spring-original.svg" alt="Spring Boot Logo" width="200"/>
</p>

---

## 📑 Índice

- [Descripción del Proyecto](#-descripción-del-proyecto)
- [Estado del Proyecto](#-estado-del-proyecto)
- [Demostración de Funciones](#-demostración-de-funciones-y-aplicaciones)
- [Acceso al Proyecto](#-acceso-al-proyecto)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Características](#-características)
- [Requisitos Previos](#-requisitos-previos)
- [Instalación y Ejecución](#-instalación-y-ejecución)
- [Endpoints de la API](#-endpoints-de-la-api)
- [Documentación API](#-documentación-api)
- [Testing](#-testing)
- [Personas Contribuyentes](#-personas-contribuyentes)
- [Personas Desarrolladoras](#-personas-desarrolladoras-del-proyecto)
- [Licencia](#-licencia)

---

## 📖 Descripción del Proyecto

**Voll.med** es una API REST robusta desarrollada en Java con Spring Boot para la gestión de una clínica médica. El sistema permite administrar médicos, pacientes y consultas médicas de manera eficiente y segura.

La aplicación implementa un sistema completo de autenticación y autorización mediante JWT (JSON Web Tokens), garantizando la seguridad en todas las operaciones. Incluye validaciones de negocio personalizadas, paginación de resultados, y una arquitectura bien estructurada siguiendo las mejores prácticas de desarrollo.

### 🎯 Funcionalidades principales:

- ✅ **CRUD completo** de médicos y pacientes
- ✅ **Sistema de reserva** y cancelación de consultas
- ✅ **Autenticación y autorización** con JWT
- ✅ **Validaciones de negocio** personalizadas
- ✅ **Paginación** de resultados
- ✅ **Documentación interactiva** con Swagger/OpenAPI
- ✅ **Migraciones de base de datos** con Flyway
- ✅ **Tests automatizados**
- ✅ **Soft delete** para registros

---

## 🚀 Estado del Proyecto

<h4 align="center"> 
  ✅ Proyecto completado y funcional 
</h4>

El proyecto se encuentra en versión `0.0.1-SNAPSHOT` y está completamente funcional con todas las características implementadas y testeadas.

---

## 🎥 Demostración de Funciones y Aplicaciones

### 1. **Autenticación de Usuarios**
```http
POST /login
Content-Type: application/json

{
  "login": "usuario@email.com",
  "contrasena": "password123"
}
```
**Respuesta:** Token JWT para autenticación en endpoints protegidos.

### 2. **Registro de Médicos**
```http
POST /medicos
Authorization: Bearer {token}
Content-Type: application/json

{
  "nombre": "Dr. Juan Pérez",
  "email": "juan.perez@hospital.com",
  "telefono": "123456789",
  "documento": "12345678",
  "especialidad": "CARDIOLOGIA",
  "direccion": {
    "calle": "Calle Principal",
    "barrio": "Centro",
    "ciudad": "Ciudad",
    "estado": "Estado",
    "codigoPostal": "12345"
  }
}
```

### 3. **Registro de Pacientes**
```http
POST /pacientes
Authorization: Bearer {token}
Content-Type: application/json

{
  "nombre": "María García",
  "email": "maria.garcia@email.com",
  "telefono": "987654321",
  "documento": "87654321",
  "direccion": {
    "calle": "Avenida Secundaria",
    "barrio": "Norte",
    "ciudad": "Ciudad",
    "estado": "Estado",
    "codigoPostal": "54321"
  }
}
```

### 4. **Reserva de Consultas**
```http
POST /consultas
Authorization: Bearer {token}
Content-Type: application/json

{
  "idPaciente": 1,
  "idMedico": 1,
  "fecha": "2026-02-15T10:00:00"
}
```

### 5. **Listado con Paginación**
```http
GET /medicos?page=0&size=10&sort=nombre
Authorization: Bearer {token}
```

### 6. **Documentación Interactiva**
Accede a la documentación Swagger en: `http://localhost:8080/swagger-ui.html`

---

## 📁 Acceso al Proyecto

### 🔗 Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/vollmed-api.git
cd vollmed-api
```

### 📦 Estructura del proyecto

```
api/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── med/voll/api/
│   │   │       ├── controller/       # Controladores REST
│   │   │       ├── domain/          # Entidades y lógica de negocio
│   │   │       ├── infra/           # Configuraciones de infraestructura
│   │   │       └── ApiApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── db/migration/        # Scripts de migración Flyway
│   └── test/                        # Tests unitarios e integración
├── pom.xml                          # Dependencias Maven
└── README.md
```

---

## 🛠️ Tecnologías Utilizadas

### Backend
- **Java 17** - Lenguaje de programación
- **Spring Boot 3.3.9** - Framework principal
- **Spring Security** - Autenticación y autorización
- **Spring Data JPA** - Persistencia de datos
- **Hibernate** - ORM

### Base de Datos
- **MySQL 8.0** - Base de datos relacional
- **Flyway** - Migraciones de base de datos

### Seguridad
- **JWT (JSON Web Tokens)** - Autenticación stateless
- **Auth0 Java JWT 4.5.0** - Librería JWT

### Documentación
- **SpringDoc OpenAPI 2.6.0** - Documentación interactiva Swagger

### Herramientas y Librerías
- **Lombok** - Reducción de código boilerplate
- **Bean Validation** - Validaciones
- **Maven** - Gestión de dependencias
- **JUnit 5** - Testing

### DevOps
- **Spring Boot DevTools** - Hot reload en desarrollo

---

## ✨ Características

### 🔐 Seguridad
- Autenticación mediante JWT
- Endpoints protegidos con Spring Security
- Tokens con expiración configurable
- Encriptación de contraseñas con BCrypt

### 📊 Gestión de Datos
- Paginación y ordenamiento de resultados
- Soft delete (eliminación lógica)
- Validaciones de negocio personalizadas
- Transacciones con @Transactional

### 📝 Base de Datos
- Migraciones versionadas con Flyway
- Relaciones entre entidades
- Índices para optimización
- Constraints de integridad

### 🧪 Testing
- Tests unitarios de controladores
- Tests de integración con base de datos H2
- Mock de dependencias con Mockito
- Cobertura de casos de uso principales

---

## 📋 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- ☑️ **Java JDK 17** o superior
- ☑️ **Maven 3.6+**
- ☑️ **MySQL 8.0+**
- ☑️ **IDE** (IntelliJ IDEA, Eclipse, VS Code)
- ☑️ **Git**

---

## 🚀 Instalación y Ejecución

### 1️⃣ Configurar la Base de Datos

Crea una base de datos MySQL:

```sql
CREATE DATABASE vollmed_api;
```

### 2️⃣ Configurar las Variables de Entorno

Edita el archivo `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost/vollmed_api
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña

api.security.token.secret=${JWT_SECRET:tu_secret_key}
```

O configura la variable de entorno:
```bash
export JWT_SECRET="tu_clave_secreta_jwt"
```

### 3️⃣ Instalar Dependencias

```bash
mvn clean install
```

### 4️⃣ Ejecutar la Aplicación

```bash
mvn spring-boot:run
```

La aplicación estará disponible en: `http://localhost:8080`

### 5️⃣ Ejecutar Tests

```bash
mvn test
```

---

## 🔌 Endpoints de la API

### 🔓 Autenticación (Sin autenticación requerida)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST   | `/login` | Iniciar sesión y obtener token JWT |

### 👨‍⚕️ Médicos (Requiere autenticación)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST   | `/medicos` | Registrar un nuevo médico |
| GET    | `/medicos` | Listar médicos activos (paginado) |
| GET    | `/medicos/{id}` | Obtener detalles de un médico |
| PUT    | `/medicos` | Actualizar datos de un médico |
| DELETE | `/medicos/{id}` | Eliminar (soft delete) un médico |

### 🧑‍🦰 Pacientes (Requiere autenticación)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST   | `/pacientes` | Registrar un nuevo paciente |
| GET    | `/pacientes` | Listar pacientes activos (paginado) |
| GET    | `/pacientes/{id}` | Obtener detalles de un paciente |
| PUT    | `/pacientes` | Actualizar datos de un paciente |
| DELETE | `/pacientes/{id}` | Eliminar (soft delete) un paciente |

### 📅 Consultas (Requiere autenticación)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST   | `/consultas` | Reservar una nueva consulta |
| DELETE | `/consultas` | Cancelar una consulta |

---

## 📚 Documentación API

La documentación interactiva de la API está disponible mediante **Swagger UI**:

- **URL:** `http://localhost:8080/swagger-ui.html`
- **OpenAPI JSON:** `http://localhost:8080/v3/api-docs`

Desde Swagger podes:
- Ver todos los endpoints disponibles
- Probar las peticiones directamente
- Ver los schemas de datos
- Autenticarte con tu token JWT

---

## 🧪 Testing

El proyecto incluye tests automatizados para:

- ✅ Controladores REST
- ✅ Repositories JPA
- ✅ Validaciones de negocio
- ✅ Seguridad y autenticación

### Ejecutar todos los tests:
```bash
mvn test
```

### Ver reporte de cobertura:
```bash
mvn test jacoco:report
```

---

## 🔧 Perfiles de Ejecución

El proyecto soporta múltiples perfiles:

### Desarrollo (por defecto)
```bash
mvn spring-boot:run
```

### Producción
```bash
mvn spring-boot:run -Dspring-boot.run.profiles=prod
```

### Testing
```bash
mvn spring-boot:run -Dspring-boot.run.profiles=test
```

---

## 🌟 Validaciones Implementadas

### Reglas de Negocio para Consultas:
- ✅ El horario de atención de la clínica es de lunes a sábado, de 07:00 a 19:00 horas
- ✅ Las consultas tienen una duración fija de 1 hora
- ✅ Las consultas deben programarse con al menos 30 minutos de anticipación
- ✅ No se permiten consultas con pacientes inactivos
- ✅ No se permiten consultas con médicos inactivos
- ✅ No se permite reservar más de una consulta el mismo día para el mismo paciente
- ✅ El médico no puede tener otra consulta en el mismo horario

---

## 👨‍💻 Personas Desarrolladoras del Proyecto

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/tu-usuario">
        <img src="https://avatars.githubusercontent.com/u/147105399?v=4" width="100px;" alt="Foto del desarrollador"/><br>
        <sub>
          <b>Fabio</b>
        </sub>
      </a>
    </td>
  </tr>
</table>

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - mira el archivo [LICENSE](LICENSE) para más detalles.

---

## 📞 Contacto

- 📧 Email: torrejonfabio@gmail.com
- 💼 LinkedIn: [Fabio Ignacio Torrejon
  ](https://www.linkedin.com/in/fabio-ignacio-torrejon/)
- 🐙 GitHub: [fabioo66](https://github.com/fabioo66)

---

## 🙏 Agradecimientos

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Alura Latam](https://www.aluracursos.com/) - Formación en desarrollo
- Comunidad de desarrolladores Java y Spring

---

<p align="center">
  <img src="https://img.shields.io/badge/Made%20with-Spring%20Boot-brightgreen?style=for-the-badge&logo=spring" alt="Made with Spring Boot">
</p>
