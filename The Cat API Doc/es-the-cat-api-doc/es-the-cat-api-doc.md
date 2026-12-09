# The-Cat-API-DOC

>
> The Cat API es una API pública para la **gestión de información** y **procesamiento de imágenes de gatos**. 🐈

Con The Cat API, puedes:

1. **Insertar** imágenes;
2. **Buscar** imágenes por ID;
3. **Eliminar** imágenes.

⚠️ _Las imágenes que no sean de gatos o que sean inapropiadas son rechazadas_. El objeto `images` representa las fotos de gatos enviadas.

# Requisitos previos

- Regístrate en [https://thecatapi.com/signup](https://thecatapi.com/signup) para recibir tu clave de API por correo electrónico.
- Informa la clave de API en el encabezado de las llamadas a través de la variable `x-api-key`.
- Utiliza la ruta [https://api.thecatapi.com/v1](https://api.thecatapi.com/v1) en las llamadas.

# Endpoints

>
> Consulta a continuación cada endpoint, sus formas de solicitud y ejemplos de _respuestas_.

## POST

🐱 **`POST / Images / Upload`** `https://api.thecatapi.com/v1/images/upload`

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
