# Frontend Web (`frontend`)

**Asignatura:** Sistemas Operativos y Distribuidos
**Grado:** Ingeniería en Inteligencia Artificial
**Proyecto:** Sistema distribuido de predicción de consumo eléctrico

---

## 1. ¿Qué es este repositorio?

`frontend` es la **interfaz web** del sistema de predicción de consumo energético. Es una página estática (HTML + CSS + JavaScript puro, sin frameworks ni build) que muestra un panel desde el que el usuario **solicita una predicción** y visualiza el resultado junto con su **trazabilidad** (identificadores de los datos y de la predicción).

No contiene lógica de negocio ni modelos de IA: se limita a llamar al servicio de orquestación por HTTP y a pintar lo que este devuelve. Es el **único punto de la arquitectura pensado para una persona**, mientras que el resto de servicios son APIs internas.

---

## 2. Contexto del proyecto completo

El sistema es una arquitectura de **microservicios distribuidos** que predice el consumo eléctrico a partir de mediciones reales de un contador. Cada pieza tiene una responsabilidad única:

| Servicio | Puerto | Responsabilidad |
| :--- | :---: | :--- |
| `frontend` | `80` | Interfaz web (este repositorio). Sólo habla con el orquestador. |
| `orchestrator-service` | `8080` | Fachada / coordinador. Expone `POST /executions` y ejecuta el flujo completo. |
| `acquisition-service` | `3001` | Obtiene las mediciones reales de la API externa Kunna y construye el vector de 7 *features*. |
| `prediction-service` | `3002` | Normaliza las *features*, ejecuta el modelo MLP en ONNX y guarda la predicción. |
| `mongodb` | `27017` (interno)<br>`127.0.0.1:27018` (host) | Base de datos donde se guardan las muestras (`prepared_samples`) y las predicciones (`predictions`). |

### Flujo de una petición

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuario (navegador)
    participant F as frontend (:80)
    participant O as orchestrator-service (:8080)
    participant A as acquisition-service (:3001)
    participant K as API Kunna
    participant P as prediction-service (:3002)
    participant M as MongoDB

    U->>F: Pulsa "Solicitar predicción"
    F->>O: POST /executions
    O->>A: POST /samples
    A->>K: Consulta de mediciones
    K-->>A: registros de consumo
    A->>M: Guarda muestra
    A-->>O: 201 { dataId, features, ... }
    O->>P: POST /predictions { features, meta: { dataId } }
    P->>M: Guarda predicción
    P-->>O: 201 { predictionId, prediction, timestamp, latencyMs }
    O-->>F: 200 { dataId, predictionId, prediction, timestamp }
    F-->>U: Muestra valor, fecha e IDs de trazabilidad
```

La ventaja de esta separación es que el frontend **no necesita conocer** ni Kunna, ni el modelo ONNX, ni MongoDB: sólo conoce un endpoint.

### Arquitectura de despliegue

Todo se levanta con un único `docker compose up` desde `repositorios/`, usando el `docker-compose.yml` común y las variables del `.env` raíz:

```mermaid
flowchart LR
    Browser["Navegador"] -->|HTTP :80| FE["frontend (httpd)"]
    Browser -->|fetch POST :8080| ORQ["orchestrator-service"]
    ORQ --> ACQ["acquisition-service"]
    ORQ --> PRE["prediction-service"]
    ACQ --> KUNNA["API Kunna"]
    ACQ --> MONGO[("mongodb")]
    PRE --> MONGO
```

> Nota: las peticiones `fetch` del navegador van directamente a `http://localhost:8080`, por lo que el puerto `8080` del orquestador debe estar publicado en el host (lo está en el `docker-compose.yml`) y tener CORS habilitado (`orchestrator-service` lo activa mediante el middleware `cors`).

---

## 3. Finalidad de cada archivo del repositorio

### `index.html` — la aplicación completa

Es el corazón del repositorio: un único documento autocontenido que incluye estructura (HTML), estilos (CSS en un bloque `<style>`) y lógica (JavaScript en un bloque `<script>`). Su finalidad es:

- **Interfaz del dashboard**: cabecera con el botón de acción, tarjeta de resultado con el valor predicho, tarjeta de trazabilidad con `dataId` y `predictionId`, y pie de página.
- **Dependencias por CDN**: carga Bootstrap 5 (maquetación y componentes) y Bootstrap Icons (iconografía) desde `cdn.jsdelivr.net`. No hay `node_modules` ni bundler; por eso el `.gitignore` de Node es sólo preventivo.
- **Estilos propios**: define variables CSS (`--energy-*`) con la paleta del proyecto y clases como `.dashboard-card`, `.btn-energy`, `.prediction-value` o `.trace-code`.

**Estados de la interfaz** (se alternan ocultando/mostrando secciones con la clase `d-none` de Bootstrap):

| Estado | Elemento | Cuándo se muestra |
| :--- | :--- | :--- |
| Inicial | `#emptyState` | Antes de pedir la primera predicción. |
| Cargando | `#loadingState` | Mientras espera la respuesta (spinner + botones deshabilitados). |
| Error | `#errorState` | Si falla la red, el HTTP o el formato de la respuesta. |
| Resultado | `#resultSection` | Si todo va bien: valor, fecha e IDs de trazabilidad. |

**Lógica JavaScript** (funciones principales):

- `predict()`: hace `fetch("http://localhost:8080/executions", { method: "POST" })`, comprueba que la respuesta sea correcta, valida que `prediction` sea numérica y rellena la interfaz con `prediction`, `timestamp`, `dataId` y `predictionId`.
- `setLoading(isLoading)`: controla qué sección se ve y deshabilita los botones para evitar peticiones simultáneas.
- `formatLocalTimestamp(iso)`: convierte la fecha ISO de la respuesta a la zona horaria del usuario.
- `showError(message)`: muestra el mensaje de error. Distingue los fallos de red/CORS (`TypeError`) de los errores HTTP o de formato.

La URL del orquestador está definida como constante al principio del script:

```js
const ORCHESTRATOR_URL = "http://localhost:8080/executions";
```

### `Dockerfile` — imagen del servidor web

Define cómo se construye y ejecuta la imagen del frontend:

```dockerfile
FROM httpd:2.4
COPY index.html /usr/local/apache2/htdocs/
```

- Parte de la imagen oficial de **Apache HTTP Server** (`httpd:2.4`).
- Copia `index.html` al directorio raíz servido (`htdocs`), de modo que se sirve en `http://localhost:80` (o el puerto que `PORT_FRONTEND` indique en el `.env` raíz, mapeado al `80` del contenedor).
- No hay paso de compilación: el contenido es estático, tal cual.

### `.gitignore` — archivos que no deben versionarse

Contiene la plantilla estándar de Node.js (logs, `node_modules/`, `dist/`, cachés de herramientas, archivos `.env`, etc.). Aunque este repositorio no tiene código Node, se mantiene porque:

- El frontend se desarrolló en el ecosistema del resto del proyecto (Node.js), y la plantilla evita que se suban accidentalmente dependencias, logs o secretos si se añaden herramientas auxiliares.
- Protege archivos sensibles como `.env`, que nunca deben entrar en el repositorio.

### `README.md` (este archivo)

Documentación del repositorio: propósito, contexto del proyecto, función de cada archivo, contrato de la API consumida y formas de ejecución.

---

## 4. Contrato de la API consumida

`POST http://localhost:8080/executions` (sin cuerpo obligatorio)

- **Éxito (`200 OK`)**:

  ```json
  {
    "dataId": "...",
    "predictionId": "...",
    "prediction": 12345.67,
    "timestamp": "2026-12-21T10:30:00.000Z"
  }
  ```

- **Errores posibles** (mostrados por la interfaz como mensaje legible):
  - `502 Bad Gateway`: fallo de un servicio interno (adquisición o predicción).
  - `504 Gateway Timeout`: un servicio interno no respondió a tiempo.
  - `500 Internal Server Error`: error interno del orquestador.

---

## 5. Tecnologías utilizadas

- **HTML5 + CSS3 + JavaScript (ES6+)**, sin framework ni etapa de build.
- **Bootstrap 5** y **Bootstrap Icons** (vía CDN).
- **`fetch` nativo** para la comunicación HTTP con el orquestador.
- **Apache HTTP Server (`httpd:2.4`)** como servidor estático dentro de Docker.
- **Docker** y **Docker Compose** para el despliegue junto al resto de servicios.

---

## 6. Cómo ejecutarlo

### Opción recomendada: todo el sistema con Docker Compose

Desde la carpeta `repositorios/` (donde están el `docker-compose.yml` y el `.env`):

```bash
docker compose up --build
```

Después abre `http://localhost:80` (o el `PORT_FRONTEND` configurado) en el navegador y pulsa **Solicitar predicción**. Es necesario que los contenedores del orquestador, adquisición, predicción y MongoDB estén en ejecución, ya que el botón llama a `localhost:8080`.

### Opción rápida: abrir sólo la página

Puedes abrir `index.html` directamente en el navegador, pero la predicción sólo funcionará si el `orchestrator-service` está escuchando en `http://localhost:8080` y permite peticiones CORS desde el origen de la página.

---

## 7. Configuración relevante

| Variable (en `.env` raíz) | Valor por defecto | Uso en el frontend |
| :--- | :---: | :--- |
| `PORT_FRONTEND` | `80` | Puerto del host mapeado al `80` del contenedor Apache. |
| `PORT_ORQ` | `8080` | Puerto del orquestador al que el navegador envía `POST /executions`. |

> La URL del orquestador está **fijada en `index.html`**. Si cambias el puerto del orquestador, debes actualizar la constante `ORCHESTRATOR_URL`.
