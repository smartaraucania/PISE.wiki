# **[API] WEB USER**

**Usuario web, puede utilizar la plataforma web y no la app.**

## **ATRIBUTOS WEB USER**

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
| isSuperUser | boolean | Requerido, default: false | Flag para saber si tiene permisos de Super Usuario |
| additionalDetails | String | No Requerido | Detalles adicionales al usuario, si fuese necesario |
| enabled | Boolean | Requerido, default: true | Flag para saber si el usuario esta habilitado en el sistema |
| isGovernment| Boolean| Requerido, default: false| Flag para saber si el usuario es tipo gobierno |
| loginHistory | Array | No Requerido | Array de objetos con historial de login |
| loginHistory.date| Date | | Fecha de Login |
| loginHistory.location| String| | Detalle del lugar donde se hizo el login |

## **METODOS WEBUSER**

| **NOMBRE METODO** | **TIPO** | **PARAMETROS** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| pre| void| next|Antes de guardar el Usuario hashea la password |
| comparePassword| void| CandidatePassword, cb| Compara la password con la que esta en BD|

## **VER TODOS LOS USUARIOS WEB (GET) (NEED ADMIN)**

Ver todos los usuarios web

> URL: /webusers?nPage={nPage}
> 
> nPage: Número de página
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con 20 usuarios web. Total de usuarios y total de páginas.
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **VER TODOS LOS USUARIOS WEB DEL TIPO DE ACTOR(GET) (NEED SUPERUSER)**

Ver todos los usuarios web correspondientes al tipo de actor. Ademas se puede filtrar por la oficina

> URL: /webusers/{actorTypeId}?nPage={nPage}&office={officeId}
> 
> idActorType: Id de tipo de actor
> 
> nPage: Número de página
> 
> officeId: Oficina del usuario (filtrar)
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con 20 usuarios web del tipo de actor. Total de usuarios y total de páginas.
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **AGREGAR USUARIO WEB (POST) (NEED SUPERUSER)**

Agregar Usuario Web del tipo actor correspondiente al usuario logueado

> URL: /webuser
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
| isSuperUser | boolean | Flag para saber si tiene permisos de Super Usuario |
| additionalDetails | String | Detalles adicionales al usuario, si fuese necesario. |

### Respuestas

**Correcta**:

*   Objeto usuario web creado
*   Cod: 201

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **EDITAR USUARIO WEB (PUT) (NEED SUPERUSER)**

Editar Usuario Web del tipo actor correspondiente al usuario logueado

> URL: /webuser/{webUserId}
> 
> webUserId: id del usuario a editar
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
| actorType_id| String | ID del tipo de actor, si es admin. |
| office_id | ID | ID de la oficina |
| isSuperUser | boolean | Flag para saber si tiene permisos de Super Usuario |
| additionalDetails | String | Detalles adicionales al usuario, si fuese necesario |

### Respuestas

**Correcta**:

*   Objeto usuario web editado
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **DESHABILITAR USUARIO WEB (GET) (NEED SUPERUSER)**

Deshabilitar Usuario Web del tipo actor correspondiente al usuario logueado. Esto hace que no pueda realizar ninguna acción en el sistema.

> URL: /webuser/{webUserId}/disable
> 
> webUserId: id del usuario a editar
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Mensaje de deshabilitado
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **HABILITAR USUARIO WEB (GET) (NEED SUPERUSER)**

Habilitar Usuario Web del tipo actor correspondiente al usuario logueado. Esto hace que un usuario deshabilitado vuelva a estarlo.

> URL: /webuser/{webUserId}/enable
> 
> webUserId: id del usuario a editar
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Mensaje de habilitado
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404