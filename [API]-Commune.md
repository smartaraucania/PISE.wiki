# **[API] COMMUNE**

**No tendrá DELETE ya que tiene muchos modelos asociados y que pueden ser afectados. Confirmar bien la creación de cada uno o editar el nombre.**

## **ATRIBUTOS COMUNA**

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| name | String | Requerido, Único | Nombre de la comuna |
| region_id | ID | Requerido, ref:'Región' | ID asociado a la región |

## **VER COMUNAS DE UNA REGIÓN (GET) (NEED AUTH)**

Ver las comunas de la región

> URL: /utils/region/{idRegion}/communes
> 
> idRegion: id de la región a ver las comunas
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con las comunas de la región
*   Cod: 200

**Incorrecta: **

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## AGREGAR COMUNA A UNA REGIÓN (POST) (NEED ADMIN)

Agregar una comuna a la región

> URL: /utils/region/{idRegion}/commune
> idRegion: id de la región al cual agregar comuna
> 
> Header: Authentication Bearer {token}

### Parámetros

| **NOMBRE PARÁMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | Texto | nombre de la comuna |
| extra | String | Extra a la región (numero, letra, etc) |

Respuestas

**Correcta**:

*   Objeto Región
*   Cod: 201

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404

## EDITAR COMUNA (PUT) (NEED ADMIN)

Método permite editar una comuna

> URL: /utils/commune/{idCommune}
> 
> Header: Authentication Bearer {token}

## Parámetros

| **NOMBRE PARÁMETRO** | **TIPO** | **DESCRIPCIÓN** |
| --- | --- | --- |
| name | Texto | Nombre de la comuna |

Respuestas

**Correcta**:

*   Objeto Comuna
*   Cod: 200

**Incorrecta**:

*   Objeto error con los errores detectados
*   Cod: 500 o 404