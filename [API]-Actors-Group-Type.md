# **[API] ACTORS GROUP Type**

**Grupo de Tipo de actores que habrán en la plataforma.**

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

## **ATRIBUTOS ACTORS GROUP TYPE**

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| groupName | String | Requerido, Único, lowercase | Nombre del grupo de tipos de actores |
| description | String | No requerido | Detalles del grupo de tipos de actores |
| logoURL | String | No requerido | URL al logo del grupo |
| actorTypes |Array | No Requerido, Ref: 'ActorType' | Arreglo de ID de ActorType que pertenece al grupo

## **VER GRUPOS DE TIPOS DE ACTORES (GET) (NEED AUTH)**

Ver todas los grupos de tipos de actores

> URL: /utils/actorsgroups
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con todos los grupos de tipos de acto
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **AGREGAR GRUPO DE ACTORES (POST) (NEED ADMIN)**

Agregar un grupo de usuarios

> URL: /utils/actorsgroup
> 
> Header: Authentication Bearer {token}

### Parámetros

| **NOMBRE PARÁMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| groupName | String | Nombre del grupo de tipos de usuario |
| description | String | Detalles del grupo de tipos de usuario |
| logoURL | String | URL al logo del grupo |

### Respuestas

**Correcta**:

*   Objeto ActorGroupType
*   Cod: 201

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## **EDITAR GRUPO DE ACTORES (PUT) (NEED ADMIN)**

Editar grupo de tipo de actores

> URL: /utils/actorsgroup/{actorsGroupId}
> 
> actorsGroupId: ID del grupo de actores a editar
> 
> Header: Authentication Bearer {token}

### Parámetros

| **NOMBRE PARÁMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| groupName | String | Nombre del grupo de tipos de usuario |
| description | String | Detalles del grupo de tipos de usuario |
| logoURL | String | URL al logo del grupo |

### Respuestas

**Correcta**:

*   Objeto ActorGroupType
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404