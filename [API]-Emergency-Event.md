# **[API] EMERGENCY EVENT**

**Eventos que suceden en una emergencia o historial**

**No tendrá DELETE ya que tiene muchos modelos asociados y que pueden ser afectados. Confirmar bien la creación de cada uno o editar el nombre. Solo ocultar o soft delete**

## **ATRIBUTOS EMERGENCY EVENT**

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| emergency_id | ID | Requerido, Ref:'Emergency' | ID de la emergencia que corresponde |
| eventType_id | ID | Requerido, Ref:'EventType' | ID del tipo de evento |
| by_actorType_id | String | Requerido | ID del tipo de actor que la crea |
| to_actorType_id | String | No Requerido | ID del tipo de actor que va dirigido (si es que) |
| description | String | No Requerido | Descripcion del evento |
| date | Date | Requerido | Hora del evento |

## **VER EVENTOS DEL TIPO DE ACTOR (GET) (NEED AUTH)**

Ver todos los eventos del tipo de actor que esta logueado

> URL: /events?nPage={nPage}
> 
> nPage: Numero de página
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con los últimos 20 eventos asociados al tipo de actor. Numero total de emergencias y páginas.
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **VER EVENTOS DE UNA EMERGENCIA (GET) (NEED AUTH)**

Ver todos los eventos de una emergencia. Siempre y cuando sea creada por el mismo tipo de actor o sea pública o tenga los permisos asociados

> URL: /emergency/{emergencyID}/events
> 
> emergencyID: ID de la emergencia a ver los eventos
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con todos los eventos asociados a la emergencia
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **VER EMERGENCIAS CON EVENTOS DEL TIPO DE ACTOR (GET) (NEED SUPERUSER)**

Ver todas las emergencias en que el tipo de actor actual haya tenido algún evento

> URL: /event/emergencies?nPage={nPage}
> 
> nPage: Numero de página
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con las ultimas 20 emergencias asociados al tipo de actor con eventos en el. Numero total de emergencias y páginas.
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **AGREGAR EVENTO A UNA EMERGENCIA(POST) (NEED AUTH)**

Agregar un evento a una emergencia. Esto agrega tambien el id del evento creado al array de eventos de la emergencia y actualiza el ultimo evento de la emergencia.

> URL: /emergency/{emergencyID}/event/
> 
> Header: Authentication Bearer {token}

### Parámetros

| **NOMBRE ATRIBUTO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| eventType_id* | String | ID Tipo de evento |
| to_actorType_id | String | No Requerido |
| description | String | Descripcion del evento |
| date* | Date | Hora del evento |

*: Parámetros requeridos

### Respuestas

**Correcta**:

*   Objeto Event agregado a la emergencia
*   Cod: 201

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404