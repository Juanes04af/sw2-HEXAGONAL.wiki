Welcome to the sw2-HEXAGONAL wiki!
## Diagrama

#### Diagrama de arquitectura inicial
<img width="1795" height="657" alt="Creación_Hexagonal" src="https://github.com/user-attachments/assets/7f98e6d8-64c3-4834-9738-c3f6ac759ec8" />

#### Diagrama de arquitectura actualizado hasta Command y Strategy

<img width="4350" height="2221" alt="diagramaArquitecturaHexa" src="https://github.com/user-attachments/assets/0256d930-0c36-4502-b0b5-22d132237963" />

#### Diagrama de arquitectura actualizado hasta State y Mediator 

<img width="3129" height="3331" alt="Diagrama Arquitectura State y Mediator" src="https://github.com/user-attachments/assets/edb55e6d-abec-4ca6-b72d-53c51e41e63c" />

### Dominio

#### Diagrama de Clases

<img width="1092" height="921" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/841ef039-5559-498e-ac30-bf51c7b544e1" />

### Diagrama Observer y Chain of Responsibility

<img width="2640" height="2025" alt="observeryCadena" src="https://github.com/user-attachments/assets/0a04d528-f3c3-4d56-9ba5-a2e5ffef4cbc" />

### Diagrama  Strategy y Command

<img width="2625" height="2235" alt="Untitled Diagram-Page-3 drawio 2" src="https://github.com/user-attachments/assets/4889537f-e8bd-44bd-8f64-79bc7ffffbd4" />

### Diagrama Mediator - State

<img width="3067" height="4407" alt="tarea10 (2) 1" src="https://github.com/user-attachments/assets/ce0b7cdc-40a4-4fed-944b-e7678a896d6c" />

### Funcionalidad 

#### Video de funcionalidad DRON

##### Funcionalidad CRUD
https://youtu.be/x8EUfs9nVqc

##### Funcionalidad State y Mediator 

https://youtu.be/EUmKnczBmmM

#### Funcionalidad Observer y Chain of Responsibility
##### Pruebas JUnit
<img width="698" height="290" alt="Captura de pantalla 2026-10-22 212006" src="https://github.com/user-attachments/assets/604a6c1c-e5a1-4cdf-bea6-400c59f49525" />

##### Pantalla 


<img width="959" height="503" alt="Captura de pantalla 2026-10-22 212323" src="https://github.com/user-attachments/assets/c5b3fcc5-2b6b-4190-97b4-aa9681faed49" />


###### 1. Suscribir y desuscribir drones (Observer)

Se elige un dron registrado y una de las cinco ciudades disponibles: Bogotá, Zagreb, Madrid, Tokio o Buenos Aires.

- **Suscribir:** el dron queda registrado como observador de esa ciudad.
- **Desuscribir:** el dron sale de la ciudad y deja de recibir el clima.

Cada ciudad tiene su propio notificador (`WeatherNotifier`), que guarda la lista de drones suscritos. Una ciudad puede tener varios drones, pero cada dron solo puede estar en una ciudad; si se suscribe a otra, se traslada automáticamente. Las suscripciones no modifican la base de datos.

###### 2. Consultar el clima (Observer)

Al pulsar **Consultar clima**, para cada ciudad con drones suscritos el sistema:

1. Consulta la **API de geocodificación** para obtener la ubicación de la ciudad.
2. Con esa ubicación, consulta la **API de clima actual**.
3. El notificador de la ciudad **avisa automáticamente** a todos sus drones, que reciben los cinco datos: temperatura, humedad, viento, presión y visibilidad.

###### 3. Validar si se puede volar (Chain of Responsibility)

El clima pasa por una cadena de cinco validadores, en este orden. Cada uno revisa una sola regla y, si se cumple, pasa el clima al siguiente:

| Validador | Regla |
|---|---|
| `TemperatureHandler` | Temperatura entre 0 °C y 40 °C |
| `HumidityHandler` | Humedad ≤ 85 % |
| `WindHandler` | Viento ≤ 40 km/h |
| `PressureHandler` | Presión entre 950 y 1050 hPa |
| `VisibilityHandler` | Visibilidad ≥ 5 km |

- Si todos aprueban: **CLIMA APTO PARA OPERACIÓN DE DRONES**.
- Si uno falla, la cadena se detiene, se registra el motivo y se muestra **CLIMA NO APTO PARA OPERACIÓN DE DRONES** con la regla incumplida.

###### 4. Tabla de resultados

Muestra cada dron suscrito con su ciudad, los cinco datos del clima que recibió, si **puede volar** y, en caso negativo, el **motivo del rechazo**.

#### SonarQube 


<img width="956" height="377" alt="Captura de pantalla 2026-11-11 133438" src="https://github.com/user-attachments/assets/f8c5c352-84f7-4c85-9fd9-0d525104601e" />
