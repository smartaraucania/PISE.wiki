# **[API] PRIVACITY**

**Tipos de privacidad que tendrán las emergencias, estas son estáticas y son:**

**- Default: Las emergencias con este tipo de privacidad podrán ser observadas por los usuarios del mismo servicio en que se crearon y ademas por entidades gubernamentales.**

**- Privada: Las emergencias con este tipo de privacidad podrán ser observadas solo por los usuarios del mismo servicio en que se crearon**

**- Publica: Las emergencias con este tipo de privacidad podrán ser observadas por cualquier usuario.**

No tendrá DELETE ya que tiene muchos modelos asociados y que pueden ser afectados. Confirmar bien la creación de cada uno o editar el nombre.

## **ATRIBUTOS PRIVACIDAD**

| **NOMBRE ATRIBUTO** | **TIPO** | **OPCIONES EN BD** | **DESCRIPCIÓN** |
| --- | --- | --- | --- |
| name | String | Requerido, Único, lowercase | Nombre de la privacidad |
| description | String | No requerido | Detalles del tipo de privacidad |

## **VER TIPOS DE PRIVACIDAD (GET) (NEED AUTH)**

Ver todas los tipos de privacidad

> URL: /utils/privacity
> 
> Header: Authentication Bearer {token}

### Respuestas

**Correcta**:

*   Listado con todos los tipos de privacidad
*   Cod: 200

Incorrecta:

*   Objeto error con los errores detectados
*   Cod: 500 o 404