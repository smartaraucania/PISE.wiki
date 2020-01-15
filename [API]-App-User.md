# **[API] APP USER**

**Usuario APP, puede utilizar la aplicación y no la web.**

## **ATRIBUTOS PRIVACIDAD**

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| name | String | Requerido | Nombre del usuario |
| lastName | String | Requerido | Apellido(s) del usuario |
| email | String | Requerido, Único, lowercase | Email del usuario |
| password | String | Requerido | Contraseña hasheada del usuario |
| phone | String | No requerido, Único | Número del usuario |
| photoURL | String | No requerido | URL a la foto del usuario |
| loginCode| String| No requerido | Código Dinamico para autorizar el login |
| token| String | No requerido | Token del login actual |
| resetCode | String | No requerido | Código para resetear contraseña |
| actorType_id | ID | Requerido, Ref: 'ActorType' | ID del tipo de actor |
| office_id | ID | No Requerido, Ref: 'Office' | ID de la oficina del usuario |
| additionalDetails | String | No Requerido | Detalles adicionales al usuario, si fuese necesario |
| enabled | boolean | Requerido, Default: true | Flag para habilitar al usuario |
| isGovernment| Boolean| Requerido, default: false| Flag para saber si el usuario es tipo gobierno |
| loginHistory | Array | No Requerido | Array de objetos con historial de login |
| loginHistory.date| Date | | Fecha de Login |
| loginHistory.location| String| | Detalle del lugar donde se hizo el login |

## **METODOS APPUSER**

| **NOMBRE METODO** | **TIPO** | **PARAMETROS** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| pre| void| next|Antes de guardar el Usuario hashea la password |
| comparePassword| void| CandidatePassword, cb| Compara la password con la que esta en BD|

## **VER TODOS LOS USUARIOS APP (GET) (NEED ADMIN)**

Ver todos los usuarios app

> URL: /appusers?nPage={nPage}
> 
> nPage: Número de página
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con los ultimos 20 usuarios app. Total de usuario y cantidad de páginas
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **VER TODOS LOS USUARIOS APP DEL TIPO DE ACTOR(GET) (NEED SUPERUSER)**

Ver todos los usuarios app correspondientes al tipo de actor

> URL: /appusers/{idActorType}?nPage={nPage}&office={officeId}
> 
> idActorType: Id de tipo de actor
> 
> nPage: Número de página
> 
> officeId: Id de la oficina
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con los ultimos 20 usuarios app del tipo de actor. Total de usuario y cantidad de páginas
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **AGREGAR USUARIO APP (POST) (NEED SUPERUSER)**

Agregar Usuario app del tipo actor correspondiente al usuario logueado. Si es admin, se debe añadir al body el tipo de actor (actorType_id)

> URL: /appuser
> 
> idActorType: Id de tipo de actor
> 
> Header: Authentication Bearer {token}

### Parámetros

| **NOMBRE PARÁMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | String | Nombre del usuario |
| lastName | String | Apellido(s) del usuario |
| email | String | Email del usuario |
| password | String | Contraseña hasheada del usuario |
| phone | String | Número del usuario |
| photoURL | String | URL a la foto del usuario |
| actorType_id*| String | ID del tipo de actor, si es admin. |
| office_id | ID | ID de la oficina |
| additionalDetails | String | Detalles adicionales al usuario, si fuese necesario. |

### Respuestas

**Correcta**:

*   Objeto usuario web creado
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **EDITAR USUARIO APP (PUT) (NEED SUPERUSER)**

Editar Usuario app del tipo actor correspondiente al usuario logueado

> URL: /webuser/{idWebUser}
> 
> idWebUser: id del usuario a editar
> 
> Header: Authentication Bearer {token}

### Parámetros

| **NOMBRE PARÁMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | String | Nombre del usuario |
| lastName | String | Apellido(s) del usuario |
| email | String | Email del usuario |
| password | String | Contraseña hasheada del usuario |
| phone | String | Número del usuario |
| photoURL | String | URL a la foto del usuario |
| actorType_id*| String | ID del tipo de actor, si es admin. |
| office_id | ID | ID de la oficina |
| additionalDetails | String | Detalles adicionales al usuario, si fuese necesario. |

### Respuestas

**Correcta**:

*   Objeto usuario app editado
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **DESHABILITAR USUARIO**APP **(GET) (NEED SUPERUSER)**

Deshabilitar Usuario app del tipo actor correspondiente al usuario logueado. Esto hace que no pueda realizar ninguna acción en el sistema.

> URL: /webuser/{idWebUser}/disable
> 
> idWebUser: id del usuario a editar
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Mensaje de deshabilitado
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **HABILITAR USUARIO** APP **(GET) (NEED SUPERUSER)**

Habilitar Usuario app del tipo actor correspondiente al usuario logueado. Esto hace que un usuario deshabilitado vuelva a estarlo.

> URL: /webuser/{idWebUser}/enable
> 
> idWebUser: id del usuario a editar
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Mensaje de habilitado
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404