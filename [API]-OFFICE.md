# **[API] OFFICE**

**Oficinas, compañias, etc donde trabaja un actor**

**No tendrá DELETE ya que tiene muchos modelos asociados y que pueden ser afectados. Confirmar bien la creación de cada uno o editar el nombre.**

## **ATRIBUTOS OFFICE**

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| name | String | Requerido, lowercase | Nombre de la oficina |
| region_id | ID | Requerido Ref: 'Region' | ID de la región que pertenece |
| commune_id | ID | Requerido, Ref: 'Commune' | ID de la comuna que pertenece |
| actorType_id | ID | Requerido, Ref: 'ActorType' | ID del tipo de actor al cual pertenece |

## **VER OFICINAS DE UN TIPO DE ACTOR (GET) (NEED AUTH)**

Ver todas las oficinas de un tipo de actor

> URL: /utils/actorstype/{actorTypeID}/offices
> 
> actorTypeID: ID del tipo actor
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con todos las oficinas de un tipo de actor
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **VER OFICINAS DE UN TIPO DE ACTOR POR COMUNA(GET) (NEED AUTH)**

Ver todas las oficinas de un tipo de actor

> URL: /utils/actorstype/{actorTypeID}/offices?commune={communeId}
> 
> communeId: ID de la comuna
> 
> actorTypeID: ID del tipo actor
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con todos las oficinas de un tipo de actor por comuna
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **VER OFICINAS POR COMUNA(GET) (NEED AUTH)**

Ver todas las oficinas de una comuna

> URL: /utils/offices?commune={communeId}
> 
> communeId: ID de la comuna
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con todos las oficinas por comuna
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **AGREGAR OFICINA A UN TIPO DE ACTOR (POST) (NEED SUPERUSER )**

Agregar una oficina a un tipo de actor

> URL: /utils/actorstype/{actorTypeID}/office
> 
> actorTypeID: ID del tipo actor
> 
> Header: Authentication Bearer {token}

### Parámetros

| **NOMBRE ATRIBUTO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | String | Nombre de la oficina |
| commune_id | ID | ID de la comuna que pertenece |

### Respuestas

**Correcta**:

*   Objeto Office
*   Cod: 201

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **EDITAR OFICINA (PUT) (NEED SUPERUSER )**

Agregar una oficina a un tipo de actor

> URL: /utils/office/{officeId}
> 
> officeId: ID de la oficina
> 
> Header: Authentication Bearer {token}

### Parámetros

| **NOMBRE ATRIBUTO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | String | Nombre de la oficina |
| commune_id | ID | ID de la comuna que pertenece |

### Respuestas

**Correcta**:

*   Objeto Office editado
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404