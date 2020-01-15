# **[API] EMERGENCY**

## **ATRIBUTOS EMERGENCIA**

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| emergencyType_id | ID | Requerido, Ref: 'EmergencyType' | ID del tipo de emergencia |
| actorType_id | ID | Requerido, Ref: 'ActorType' | ID del tipo de actor que crea la emergencia |
| privacity_id | ID | Requerido, Default: ID DEFAULT,  Ref: 'Privacity' | ID del tipo de privacidad de la emergencia |
| details | String | No Requerido | Detalles de la emergencia |
| address | String | Requerido | Dirección de la emergencia |
| location | Objeto |  |  |
| [location.lat](http://location.lat) | double | No requerido | Latitud de la ubicación de la emergencia |
| location.lng | double | No requerido | Latitud de la ubicación de la emergencia |
| date | Date | Requerido | Fecha del acontecimiento |
| events | Array de ID | No requerido, Ref:'EmergencyEvents' | Array con los ID de los eventos de la emergencia |
| initialReport | Objeto |  |  |
| initialReport.text | String | No requerido | Texto del reporte inicial |
| initialReport.photosURL | Array de String | No requerido | Array con URL de fotos para añadir al reporte inicial |
| initialReport.user_id | ID | No requerido | Último ID del usuario que editó el reporte inicial |
| initialReport.privacity_id | ID | No requerido, Ref: 'Privacity' | ID de la privacidad del reporte inicial |

## **VER TODAS LAS EMERGENCIAS (GET) (NEED AUTH)**

Ver emergencias correspondientes al tipo de actor y si son públicas. Obtiene de 20 en 20

> URL: /emergencies?page={nPage}
> 
> nPage: número de página a traer
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con las últimas 20 emergencias del tipo de actor y públicas junto a la página en la que esta, numero total de emergencias y paginas.
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **VER EMERGENCIAS SOLO POR EL MISMO TIPO DE ACTOR (GET) (NEEDAUTH)**

Ver emergencias correspondientes al tipo de actor. Obtiene de 20 en 20

> URL: /emergencies/{idActorType}?page={nPage}
> 
> idActorType: ID del tipo de actor
> 
> nPage: número de página a traer
> 
> Header: Authentication Bearer {token}

### Respuestas

Correcta:

*   Listado con ultimas 20 emergencias del tipo de actor, junto a la página en la que esta, numero total de emergencias y paginas.
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **AGREGAR EMERGENCIA (POST) (NEED SUPERUSER)**

Agregar emergencia

> URL: /emegency
> 
> Header: Authentication Bearer {token}

### Parámetros

*   emergencyType_id| ID| Requerido, Ref: 'EmergencyType' | ID del tipo de emergencia
*   actorType_id| ID | Requerido, Ref: 'ActorType'| ID del tipo de actor que crea la emergencia
*   privacity_id | ID | Requerido, Default: ID DEFAULT, Ref: 'Privacity' | ID del tipo de privacidad de la emergencia
*   details| String | No Requerido | Detalles de la emergencia
*   address | String | Requerido | Dirección de la emergencia
*   [location.lat](http://location.lat) | double | No requerido | Latitud de la ubicación de la emergencia
*   location.lng | double | No requerido | Latitud de la ubicación de la emergencia
*   date | Date | Requerido | Fecha del acontecimiento
*   events
*   event.eventType_id | ID | Requerido, Ref: 'EventType' | ID del tipo de evento
*   event.userApp_id | ID | No requerido, Ref: 'AppUser' | ID de usuario de la app quien hizo el evento
*   event.userWeb_id | ID | No requerido, Ref: 'WebUser' |ID de usuario de la web quien hizo el evento
*   event.description| String | No requerido |Texto descripción del evento si es necesario
*   initialReport
*   initialReport.text | String | No requerido | Texto del reporte inicial
*   initialReport.photosURL| Array de String | No requerido | Array con URL de fotos para añadir al reporte inicial
*   initialReport.user_id| ID| No requerido | Último ID del usuario que editó el reporte inicial
*   initialReport.privacity| ID| No requerido, Ref: 'Privacity' | ID de la privacidad del reporte inicial

### Respuestas

**Correcta**:

*   Objeto emergencia creado
*   Cod: 201

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **EDITAR EMERGENCIA (PUT) (NEED SUPERUSER)**

Editar emergencia creada anteriormente por el mismo usuario

> URL: /emergency/{idEmergency}
> 
> idEmergency: Id de la emergencia
> 
> Header: Authentication Bearer {token}

### Parámetros

*   emergencyType_id| ID| Requerido, Ref: 'EmergencyType' | ID del tipo de emergencia
*   privacity_id | ID | Requerido, Default: ID DEFAULT, Ref: 'Privacity' | ID del tipo de privacidad de la emergencia
*   details| String | No Requerido | Detalles de la emergencia
*   address | String | Requerido | Dirección de la emergencia
*   [location.lat](http://location.lat) | double | No requerido | Latitud de la ubicación de la emergencia
*   location.lng | double | No requerido | Latitud de la ubicación de la emergencia
*   date | Date | Requerido | Fecha del acontecimiento
*   events
*   event.eventType_id | ID | Requerido, Ref: 'EventType' | ID del tipo de evento
*   event.userApp_id | ID | No requerido, Ref: 'AppUser' | ID de usuario de la app quien hizo el evento
*   event.userWeb_id | ID | No requerido, Ref: 'WebUser' |ID de usuario de la web quien hizo el evento
*   event.description| String | No requerido |Texto descripción del evento si es necesario
*   initialReport
*   initialReport.text | String | No requerido | Texto del reporte inicial
*   initialReport.photosURL| Array de String | No requerido | Array con URL de fotos para añadir al reporte inicial
*   initialReport.user_id| ID| No requerido | Último ID del usuario que editó el reporte inicial
*   initialReport.privacity| ID| No requerido, Ref: 'Privacity' | ID de la privacidad del reporte inicial

### Respuestas

**Correcta**:

*   Objeto emergencia editado
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404