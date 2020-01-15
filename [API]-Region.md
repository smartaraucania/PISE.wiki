# **[API] REGION**

**No tendrá DELETE ya que tiene muchos modelos asociados y que pueden ser afectados. Confirmar bien la creación de cada uno o editar el nombre.**

## **ATRIBUTOS REGION**

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| extra | String | No requerido, lower | Extra a la región (numero, letra, etc) |
| name | String | Requerido, Único, lower | Nombre de la región |
| country_id | ID | Requerido, ref:'Country', | ID asociado al país |

## **VER REGIONES DE UN PAÍS (GET) (NEED AUTH**

Ver las regiones del país

> URL: /utils/country/{countryId}/regions
> countryId: id del país a ver las regiones
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con las regiones del país
*   Cod: 200

**Incorrecta: **

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## AGREGAR REGION A UN PAÍS (POST) (NEED ADMIN)

Agregar una región al país

> URL: /utils/country/{countryId}/region
> countryId: id del país al cual agregar región
> 
> Header: Authentication Bearer {token}

### Parámetros

| **NOMBRE PARÁMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | Texto | nombre de la región |
| extra | String | Extra a la región (numero, letra, etc) |

Respuestas

**Correcta**:

*   Objeto Región
*   Cod: 201

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## EDITAR REGIÓN (PUT) (NEED ADMIN)

Método permite editar una región

> URL: /utils/region/{regionId}
> 
> regionId: ID de region
> 
> Header: Authentication Bearer {token}

## Parámetros

| **NOMBRE PARÁMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | Texto | Nombre de la región |
| extra | String | No requerido, Único, lower |

Respuestas

**Correcta**:

*   Objeto Región
*   Cod: 200

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404