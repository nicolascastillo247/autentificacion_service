# Microservicio Autentificacion (autentificacion_service)

Microservicio del sistema **EcoMarket SPA** encargado de la autentificacion de usuarios. Valida las credenciales contra el microservicio de Usuario y registra cada inicio de sesion exitoso.

## Tecnologias

- Java 25
- Spring Boot 4.1.0
- Spring Data JPA
- MySQL (produccion) / H2 (pruebas)
- Lombok
- Maven

## Puerto

```
9092
```

## Estructura del paquete

`com.example.Autentificacion_service`

> Nota: el paquete usa "Autentificacion" con A mayuscula.

## Modelo de datos

### Entidad: Autentificacion (tabla `autentificacion_users`)

| Campo | Tipo | Descripcion |
|---|---|---|
| idAutentificacion | Long | Identificador, autogenerado |
| emailUsuario | String | Email con el que se inicia sesion (obligatorio) |
| password | String | Contrasena ingresada (obligatorio) |
| fechaLogin | LocalDateTime | Fecha y hora del inicio de sesion |
| idUsuario | Long | Referencia al usuario autentificado |

### DTO: UsuarioDTO

Datos que se reciben de Usuario: `idUsuario`, `nombre`, `apellido`, `emailUsuario`, `password`, `rol`.

## Endpoints

Ruta base: `/api/v1/autentificacion`

| Metodo | Ruta | Descripcion | Respuestas |
|---|---|---|---|
| POST | `/api/v1/autentificacion/login` | Valida credenciales e inicia sesion | 200 OK / 409 CONFLICT |
| GET | `/api/v1/autentificacion` | Lista todos los registros de login | 200 OK / 404 NOT FOUND |

## Logica destacada

- El `login` consulta al microservicio de Usuario por email. Si el usuario no existe o la contrasena no coincide, devuelve el mensaje "Credenciales incorrectas".
- Si las credenciales son correctas, registra el login (con fecha y idUsuario) y devuelve un mensaje de bienvenida con el nombre y rol del usuario.
- Si el servicio de Usuario no responde, el endpoint devuelve 409 CONFLICT.

## Comunicacion con otros microservicios

Mediante `RestTemplate`:

- **Usuario** (`http://localhost:8081/api/v1/usuarios/emailUsuario/{emailUsuario}`): obtiene los datos del usuario para validar las credenciales.

## Como ejecutar las pruebas

```bash
./mvnw test
```

Las pruebas usan H2 en memoria (perfil `test`). Incluye pruebas unitarias del service (Mockito), del controller (`@WebMvcTest`) y de integracion (`@SpringBootTest` con H2).
