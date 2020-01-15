# **[API] Country**

## **ATRIBUTOS COUNTRY**

**No tendrá DELETE ya que tiene muchos modelos asociados y que pueden ser afectados. Confirmar bien la creación de cada uno o editar el nombre.**

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| name | String | Requerido, Único y Minúsculas | Nombre del país |

## **VER PAISES (GET) (NEED AUTH)**

Ver listado de países

> URL: /utils/countries
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Array con todos los países en la BD .
*   Cod: 200

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## AGREGAR PAIS (POST) (NEED ADMIN)

Método permite agregar un país

> URL: /utils/country
> 
> Header: Authentication Bearer {token}

## Parametros

| **NOMBRE PARAMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | Texto | Nombre del país |

### Respuestas

**Correcta**:

*   Objeto País
*   Cod: 201

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## EDITAR PAIS (PUT) (NEED ADMIN)

Método permite editar un país

> URL: /utils/country/{countryId}
> 
> countryId: ID del pais
> 
> Header: Authentication Bearer {token}

## Parametros

| **NOMBRE PARÁMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | Texto | Nombre del país |

Respuestas

**Correcta**:

*   Objeto País
*   Cod: 200

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404