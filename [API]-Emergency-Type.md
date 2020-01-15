# **[API] EMERGENCY TYPE**

**Tipos de emergencia que habrán en la plataforma**

**La idea es obtener los códigos y su descripción de las emergencias de bomberos, y de otras  como carabineros, y también que se puedan agregar fácilmente.**

**No tendrá DELETE ya que tiene muchos modelos asociados y que pueden ser afectados. Confirmar bien la creación de cada uno o editar el nombre.**

## **ATRIBUTOS EMERGENCY TYPE**

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
|name| String | Requerido, Único, lowercase |Nombre del tipo de emergencia|
|description | String | No requerido | Descripcion del tipo de emergencia|
| actorType_id| String | Requerido | ID del tipo de actor que la crea|

## **VER TIPOS DE EMERGENCIA DEL TIPO DE ACTOR (GET) (NEED AUTH)**

Ver todos los tipos de emergencia del tipo de actor

> URL: /utils/emergencytypes/{actorTypeId}.
> 
> actorTypeId: ID del tipo de actor
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con todos los tipos de emergencia asociados al tipo de actor 
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **AGREGAR TIPO DE EMERGENCIA (POST) (NEED SUPERUSER)**

Agregar un tipo de emergencia. Esta emergencia se le incluye la id del usuario actual

> URL: /utils/emergencytypes
> 
> Header: Authentication Bearer {token}

### Parámetros
| **NOMBRE PARÁMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
|name| String | Nombre del tipo de emergencia|
| description | String | Descripcion del tipo de emergencia|
| actorType_id| String | Requerido | ID del tipo de actor que la crea|

### Respuestas

**Correcta**:

*   Objeto UserType
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404


## **EDITAR TIPO DE EMERGENCIA (PUT) (NEED SUPERUSER)**

Editar un tipo de emergencia, es necesario que el id de actorType sea el mismo del superusuario.

> URL: /utils/emergencytypes/{idEmergencyType}
> 
> idEmergencyType: Id de tipo de emergencia a editar
> 
> Header: Authentication Bearer {token}

### Parámetros
| **NOMBRE PARÁMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| name| String | Nombre del tipo de emergencia|
|  description | String | Descripcion del tipo de emergencia|

### Respuestas

Correcta:

*   Objeto Emergency Type editado
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados y no procesa ningún tipo de emergencia
*   Cod: 500 o 404