# The-Cat-API-DOC

>
> The Cat API es una API pública para la **gestión de información** y **procesamiento de imágenes de gatos**. 🐈

Con The Cat API, puedes:

1. **Insertar** imágenes;
2. **Buscar** imágenes por ID;
3. **Eliminar** imágenes.

⚠️ _Las imágenes que no sean de gatos o que resulten inapropiadas son rechazadas_. El objeto `images` representa las fotos de gatos enviadas.

# Requisitos previos

- Regístrate en [https://thecatapi.com/signup](https://thecatapi.com/signup) para recibir tu clave de API por correo electrónico.
- Indica la clave de API en la cabecera de las llamadas mediante la variable `x-api-key`.
- Usa la ruta [https://api.thecatapi.com/v1](https://api.thecatapi.com/v1) en las llamadas.

# Endpoints

>
> Revisa a continuación cada endpoint, sus formas de solicitud y ejemplos de _respuestas_.

## POST

🐱 **`POST / Images / Upload`** `[https://api.thecatapi.com/v1/images/upload](https://api.thecatapi.com/v1/images/upload)`

Este endpoint **inserta** una nueva imagen en el sistema cargando un archivo de imagen de gato **válido**, como:

- .gif
- .jpg
- .png

**Cuerpo de la solicitud**

| Nombre | Descripción | Tipo | Obligatorio |
|------|-----------|------|-------------|
| `file` | Archivo en .gif, .png o .jpg | `file` | Sí |
| `sub_id` | ID para identificación interna. | `string` | No |


### **Ejemplo de solicitud:**

```
curl --location --request POST 'https://api.thecatapi.com/v1/images/upload' \
--header 'x-api-key: live_g6EUZSGbkMsKSuQm1OyWDVeLrLSnoCMcps2f7BMcDq6Alt2Y9Z606aj1uF6sPF35' \
--form 'file=@"iQzJdW8Ds/Mia.jpg"'
```

![Mia](https://user-images.githubusercontent.com/105396649/207432035-c638a387-f243-4983-8af5-fcf7e0c94011.jpg)

😻 El código de respuesta `201 Created` indica que el registro de la imagen se creó correctamente. Devuelve un JSON que incluye el nuevo ID.

### **Ejemplo de _cuerpo de respuesta_:**

``` json
{
    "id": "RyOzgrhxk",    
    "url": "https://cdn2.thecatapi.com/images/RyOzgrhxk.jpg",   
    "width": 1047,    
    "height": 647,    
    "original_filename": "Mia.jpg",    
    "pending": 0,    
    "approved": 1  
}
```

### **Respuestas de error:**

-  `400 Bad request` Datos de archivo no válidos. Verifica que estés enviando el formato formdata.append('file', ...} format'.

-  `400 Bad request` Classifcation failed: correct animal found.

-  `401 Unauthorized` No autorizado.

-  `500 Internal Server Error` Error interno del servidor. 

## GET por ID

🐱 **`GET /images/{image_id}`** `[https://api.thecatapi.com/v1/images/](https://api.thecatapi.com/v1/images/){{image_id}}`

Este endpoint **obtiene** la imagen correspondiente al **_parámetro de ruta_** `image_id`.

### **Ejemplo de solicitud:**

```
curl --location --request GET 'https://api.thecatapi.com/v1/images/6qmirugX0' \
--header 'x-api-key: live_g6EUZSGbkMsKSuQm1OyWDVeLrLSnoCMcps2f7BMcDq6Alt2Y9Z606aj1uF6sPF35'
```

![Mia2](https://user-images.githubusercontent.com/105396649/207641262-48edba35-f423-4835-84ce-7f9109237485.jpg)

😻 El código de respuesta `200 OK` indica que la consulta se ejecutó con éxito. Devuelve un JSON con toda la información de la imagen.

### **Ejemplo de _cuerpo de respuesta_:**

``` json

{
    "id": "6qmirugX0",
    "url": "https://cdn2.thecatapi.com/images/6qmirugX0.jpg",
    "width": 1047,
    "height": 647,
    "sub_id": null
}

```

### **Respuesta de error:**

- `400 Bad request` No se pudo encontrar una imagen que coincida con el 'id' xxxxx pasado. En caso de que el `image_id` introducido sea incorrecto.

## GET tus imágenes subidas

🐱 **`GET /images`** [`https://api.thecatapi.com/v1/images`](https://api.thecatapi.com/v1/images)

Este endpoint **obtiene** todas las imágenes subidas a tu cuenta mediante `/images/upload`.

Filtra los resultados usando los parámetros de `query` a continuación:

| Parámetro | Descripción | Tipo | Obligatorio |
| :--- | :--- | :--- | :--- |
| `limit` | Cantidad de resultados a devolver. El valor máximo es 25. El valor por defecto es 1. | `integer` | Sí |
| `mime_types` | Los tipos de imagen a devolver: `.gif`, `.jpg` o `.png`. Devuelve todos los tipos por defecto. | `string` delimitado por comas. | No |
| `order` | Orden de devolución: `RANDOM`, `ASC` o `DESC`. El valor por defecto es `RANDOM`. | `string` | No |

### **Ejemplo de _solicitud_ con parámetros `limit` 25 y `order` ASC:**

```bash
curl --location --request GET '[https://api.thecatapi.com/v1/images?limit=25&order=ASC](https://api.thecatapi.com/v1/images?limit=25&order=ASC)' \
--header 'x-api-key: live_g6EUZSGbkMsKSuQm1OyWDVeLrLSnoCMcps2f7BMcDq6Alt2Y9Z606aj1uF6sPF35'

### **Ejemplo de _cuerpo de respuesta_:**

```json
[
    {
        "breeds": [],
        "id": "RyOzgrhxk",
        "url": "[https://cdn2.thecatapi.com/images/RyOzgrhxk.jpg](https://cdn2.thecatapi.com/images/RyOzgrhxk.jpg)",
        "width": 1047,
        "height": 647,
        "sub_id": null,
        "created_at": "2022-12-13T16:43:59.000Z",
        "original_filename": "Mia.jpg",
        "breed_ids": null
    },
    {
        "breeds": [],
        "id": "6qmirugX0",
        "url": "[https://cdn2.thecatapi.com/images/6qmirugX0.jpg](https://cdn2.thecatapi.com/images/6qmirugX0.jpg)",
        "width": 1047,
        "height": 647,
        "sub_id": null,
        "created_at": "2022-12-14T13:13:49.000Z",
        "original_filename": "081E825A-1D2D-49C4-A659-818CC053E421.jpeg",
        "breed_ids": null
    }
]
```

## DELETE una imagen específica

🐱 **`DELETE /images/{image_id}`** [`https://api.thecatapi.com/v1/images/{{image_id}}`](https://api.thecatapi.com/v1/images/{{image_id}})

Este endpoint **elimina** la imagen correspondiente al parámetro `image_id` pasado como parámetro de `path`.

### **Ejemplo de _solicitud_:**

```bash
curl --location --request DELETE '[https://api.thecatapi.com/v1/images/FBqMvFgx5](https://api.thecatapi.com/v1/images/FBqMvFgx5)' \
--header 'x-api-key: live_g6EUZSGbkMsKSuQm1OyWDVeLrLSnoCMcps2f7BMcDq6Alt2Y9Z606aj1uF6sPF35'
```
<img width="694" height="335" alt="image" src="https://github.com/user-attachments/assets/e50cbffc-7eae-4509-be1b-7fb0ed9b0506" />

😻 El código de respuesta `204 No Content` indica que la eliminación se realizó con éxito. Devuelve un JSON vacío.

### **Respuesta de error:**

- `400 Bad request` `INVALID_DATA`. En caso de que el `image_id` se introduzca de forma incorrecta.
