# **[API] ACTOR Type**

**Tipo de actores que habrán en la plataforma.**

**En primera instancia, existen 3 ramas principales, con sus respectivos actores:**

**1\. Servicios de emergencia:**

*   **Ambulancia**
*   **Bomberos**
*   **Carabineros**
*   **PDI**

2\. Servicios Básicos

*   **Agua**
*   **Luz**
*   **Gas**
*   **Otros**

3\. Gobierno

*   **Onemi**
*   **Municipalidad**
*   **Gobierno Regional**
*   **Otros**

**No tendrá DELETE ya que tiene muchos modelos asociados y que pueden ser afectados. Confirmar bien la creación de cada uno o editar el nombre.**

## **ATRIBUTOS ACTOR TYPE**

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| name | String | Requerido, único, lowercase | Nombre del tipo de actor |
| logoURL | String | No requerido | URL al logo del tipo de actor |

## **VER TIPOS DE ACTORES DE UN GRUPO (GET) (NEED AUTH)**

Ver todas los tipos de actores

> URL: /utils/actorsgroups/{actorsGroupID}/actorTypes
> 
> actorsGroupID: ID de grupo de actores
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con todos los tipos de actores del grupo
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **AGREGAR TIPO DE ACTOR AL GRUPO (POST) (NEED ADMIN)**

Agregar un grupo de usuarios

> URL: /utils/actorsgroups/{actorsGroupID}/actorType
> 
> actorsGroupID: ID de grupo de actores
> 
> Header: Authentication Bearer {token}

### Parámetros

| **NOMBRE PARÁMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | String | Nombre del tipo de usuario |
| logoURL | String | URL al logo del tipo de usuario |

### Respuestas

**Correcta**:

*   Objeto ActorsGroupType
*   Cod: 201

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **EDITAR TIPO DE ACTOR (PUT) (NEED ADMIN)**

Editar tipo de actor

> URL: /utils/actortype/{actorTypeID}
> 
> actorTypeID: ID del tipo de actor a editar
> 
> Header: Authentication Bearer {token}

### Parámetros

| **NOMBRE PARÁMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | String | Nombre del tipo de usuario |
| logoURL | String | URL al logo del tipo de usuario |

### Respuestas

**Correcta**:

*   Objeto ActorType editado
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404