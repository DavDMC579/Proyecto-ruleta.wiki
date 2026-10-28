### Requerimientos Funcionales

| Código | Descripción | Usuario funcional |
| :--- | :--- | :--- |
| RQ01 | El sistema permite realizar diferentes tipos de apuestas en la ruleta, incluyendo apuestas por número específico, color (rojo/negro) y paridad (par/impar). | @jugador |
| RQ02 | El juego se divide en rondas donde se debe alcanzar una cuota objetivo, partiendo del balance inicial, para avanzar al siguiente nivel. | @jugador |
| RQ03 | El sistema exige una apuesta mínima obligatoria por ronda; si los fondos son insuficientes para cubrirla, la partida se pierde. | @sistema |
| RQ04 | El sistema calcula una cuota dinámica que escala de forma proporcional la dificultad de la siguiente ronda si se supera el objetivo por un margen amplio. | @sistema |
| RQ05 | El sistema ofrece elegir una ventaja estratégica al superar la ronda: Money Boost (+50% balance inicial), Clairvoyance (revela el número) o Loss Mitigation (-50% pérdidas). | @jugador |
| RQ06 | El sistema guarda el progreso de la partida, incluyendo el balance actual y el nivel o ronda alcanzada, para permitir reanudar el juego posteriormente. | @sistema |
| RQ07 | El menú del juego debe incluir una sección o panel informativo que le enseñe al usuario cómo funcionan los multiplicadores y los valores de ganancia de la ruleta según el tipo de apuesta realizada. | @jugador |
### Requerimientos Técnicos y Arquitectura

| Código | Descripción | Usuario funcional |
| :--- | :--- | :--- |
| RQ07 | El proyecto se desarrolla en el lenguaje Java e implementa la gestión de dependencias y construcción mediante Maven. | @vinni |
| RQ08 | El sistema se conecta a una base de datos PostgreSQL para el almacenamiento persistente del estado de las partidas y la información de los jugadores. | @vinni |
| RQ09 | Todo el código fuente (clases, variables y métodos) se estructura y encapsula de forma estricta utilizando el idioma inglés como estándar de nomenclatura. | @vinni |
| RQ10 | El sistema se estructura bajo una arquitectura multicapa desacoplada lógicamente en los componentes: Model, View/Controller, Service y DAO. | @vinni |
| RQ11 | El código implementa el uso de objetos DTO, patrón DAO con interfaces, patrón Factory para apuestas y el principio de Inversión de Dependencias (SOLID). | @vinni |
| RQ12 | El proyecto incluye la ejecución de pruebas unitarias automatizadas para validar la lógica matemática de las apuestas, la gestión del balance y la ruleta. | @vinni |