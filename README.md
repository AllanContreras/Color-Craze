# Color Craze

Videojuego multijugador en línea: cada jugador pinta plataformas con su color y gana quien sume más puntos en partidas de 60 segundos.

> Proyecto universitario, Escuela Colombiana de Ingeniería Julio Garavito (2025).

## Funcionalidades

- Salas con código de 6 caracteres y selección de avatar.
- Movimiento y marcador en tiempo real por WebSocket (STOMP).
- Registro, inicio de sesión y modo invitado con JWT.
- Límite de mensajes por jugador para evitar abusos.
- Recuperación opcional de partidas con Redis.

## Tecnologías

| Capa | Herramientas |
|---|---|
| Backend | Java 17, Spring Boot 3.5, Spring Security, WebSocket |
| Frontend | React 18, Vite, Axios, STOMP |
| Datos | MongoDB, Redis (opcional) |
| Calidad | JUnit, JaCoCo, Vitest, SonarCloud, k6 |
| Despliegue | Railway, GitHub Actions, Azure DevOps |

## Cómo ejecutarlo

**Requisitos:** Java 17, Node.js 18 o superior y una base de datos MongoDB.

1. Define la conexión a MongoDB como variable de entorno. Nunca la subas al repositorio.

   ```bash
   export MONGODB_URI="tu-cadena-de-conexion"
   ```

2. Inicia el backend en `http://localhost:8080`.

   ```bash
   ./mvnw spring-boot:run
   ```

3. Inicia el frontend en otra terminal.

   ```bash
   cd frontend
   npm install
   npm run dev
   ```

## Pruebas

```bash
./mvnw test
cd frontend && npm test
```

Las pruebas de carga están en `scripts/load`.

## Arquitectura

Las decisiones técnicas están en [`docs/adr`](docs/adr) y los escenarios de calidad en [`docs/quality-scenarios.md`](docs/quality-scenarios.md).

## Autor

[Allan Contreras](https://github.com/AllanContreras)
