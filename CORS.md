# Contexto
La seguridad de un navegador impide que una pagina web realice solicitudes a un dominio diferente. Esta restriccion se llama politica del mismo origen. La politica del mismo origen impide que un sitio malicioso lea datos confidenciales desde otro sitio. En muchos casos, es posible que sea necesario permitir que otros sitios realicen solicitudes de origen cruzado a su aplicacion (Ejemplo: Cuando se exponen APIS).

# Intercambio de recursos de origen cruzado (CORS)
* Los CORS es un estandard de la W3C que permite a un servidor flexibilizar la politica del mismo origen.
* Los CORS permite que un servidor habilite explicitamente algunas solicitudes de origen cruzado mientras rechaza otras.
* Los CORS es mas seguro y flexible que las tecnicas anteriores, como JSONP.
* Los CORS no es una caracteristica de seguridad. Los CORS flexibiliza la seguridad. Una API no es mas segura al permitir CORS.

![image](https://github.com/ReinelPuentes92/ArquitectDDD/assets/56853061/7d136dbf-298f-4724-844c-a98f9ef8a207)

# Politica del mismo origen
* Son cuando dos urls tienen el mismo origen, esquemas, host y puerto iguales: Ejemplo
https://example.com.co/index.html
https://example.com.co/home.html
* URLS que tiene los dominios diferentes
https://example.net
https://www.example.com/footer.html

# Opciones politica de CORS
**Establecer origenes permitidos**
* **AllowAnyOrigin:** Permite solicitudes CORS desde todos los origenes con cualquier esquema (http o https). Esta opcion es insegura por que cualquier sitio web puede realizar solicitudes de origen cruzado a la aplicacion.
* **WithOrigins:** Permite solicitudes CORS desde origenes especificos.

**Establecer los metodos permitidos**
* **AllowAnyMethod:** Permite cualquier método HTTP(GET, POST, etc).
* **WithMethods:** Permite especificar método HTTP.

**Establecer encabezados de solicitud permitidos**
* **AllowAnyHeader:** Permite todos los encabezados en la solicitud.
* **WithHeaders:** Permite que se envien encabezados especificos en una solicitud CORS.

**Establecer encabezados de respuesta espuesto**
* Los encabezados de la respuesta que estan disponibles de forma predeterminada son (Cache-Control, Content-Language, Content-Type, Expires, Last-Modified, Pragma).
* **WithExposedHeaders:** Permite que otros encabezados estén disponibles para la aplicacion (x-custom-header).

**Credenciales en solicitudes de origen cruzado**
* De forma predeterminada, el navegador no envia credenciales con una solicitud de origen cruzado.
* **AllowCredentials:** Permite credenciales de origen cruzado.

**NOTA:** Permitir credenciales de origen cruzado es un riesgo de seguridad.  