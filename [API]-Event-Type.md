# **[API] EVENT TYPE**

**Tipos de evento que puede suceder en una emergencia**

**No tendrá DELETE ya que tiene muchos modelos asociados y que pueden ser afectados. Confirmar bien la creación de cada uno o editar el nombre.**

## **ATRIBUTOS EVENT TYPE**

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| name | String | Requerido, Único, lowercase | Nombre del tipo de evento |
| description | String | No requerido | Descripcion del tipo de evento |
| actorType_id | String | Requerido | ID del tipo de actor que la crea |

## **VER TIPOS DE EVENTOS DEL TIPO DE USUARIO (GET) (NEED AUTH)**

Ver todos los tipos de emergencia del tipo de usuario que esta logueado

> URL: /utils/eventstype
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con todos los tipos de emergencia asociados al tipo de usuario
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **AGREGAR TIPO DE EVENTO (POST) (NEED SUPERUSER)**

Agregar un tipo de evento.

> URL: /utils/eventtype
> 
> Header: Authentication Bearer {token}

### Parámetros

| **NOMBRE ATRIBUTO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | String | Requerido, Único, lowercase |
| description | String | No requerido |
| actorType_id | String | No requerido |

### Respuestas

**Correcta**:

*   Objeto EventType
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **EDITAR TIPO DE EVENTO (PUT) (NEED SUPERUSER)**

Editar un tipo de evento, es necesario que el id de userType sea el mismo del superusuario.

> URL: /utils/eventtype/{idEventType}
> 
> idEventType: Id de tipo de evento a editar
> 
> Header: Authentication Bearer {token}

### Parámetros

| **NOMBRE ATRIBUTO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | String | Requerido, Único, lowercase |
| description | String | Requerido, puede ser nulo el texto |

### Respuestas

Correcta:

*   Objeto EventType editado
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados y no procesa ningún tipo de emergencia
*   Cod: 500 o 404