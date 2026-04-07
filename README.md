# InvoLite

InvoLite es una app ligera para crear facturas, proformas y presupuestos desde el navegador. No depende de frameworks, responde bien en escritorio y movil, y te deja trabajar con vista previa en tiempo real, PDF, guardado local y respaldos en JSON.

## Que incluye

- Uso directo en navegador, sin build obligatorio.
- 5 plantillas visuales para distintos estilos de documento.
- 7 idiomas en la interfaz.
- Varias monedas, incluido MXN.
- Guardado local automatico en localStorage.
- Exportacion e importacion de respaldos en JSON.
- Generacion de PDF desde la vista previa.
- Logo personalizado y datos de empresa editables.

## Inicio rapido

1. Abre index.html en un navegador moderno.
2. Si vas a trabajar seguido con exportacion a PDF, levanta un servidor local.
3. Completa los datos del documento, del cliente y de los conceptos.
4. Descarga el PDF o guarda un respaldo de los datos.

### Servidor local opcional

Con PHP:

```bash
php -S localhost:8000
```

Con Python:

```bash
python -m http.server 8000
```

Despues abre http://localhost:8000

## Funciones principales

- Factura, proforma y presupuesto en el mismo flujo.
- Vista previa inmediata con cambio de plantilla al momento.
- Editor lateral en movil para aprovechar mejor la pantalla.
- Impuestos, descuentos fijos o porcentuales y calculo automatico de totales.
- Selector de idioma y moneda.
- Carga y eliminacion de logo.
- Respaldo e importacion de datos en JSON.
- Recuperacion automatica del ultimo estado guardado.

## Privacidad

InvoLite no envia los datos de tus facturas a servidores externos ni depende de APIs remotas para guardar la informacion del documento. El contenido con el que trabajas se queda en el navegador del usuario y se guarda localmente en localStorage cuando corresponde.

En la configuracion actual del proyecto solo hay conexiones externas en estos casos:

- Google Fonts, para cargar tipografias desde fonts.googleapis.com y fonts.gstatic.com.
- El CDN de html2pdf.js, que se carga cuando se necesita generar el PDF.

Fuera de eso, las lecturas que hace la app son locales al propio proyecto, por ejemplo para cargar plantillas HTML o translations.json.

Si quieres una version todavia mas cerrada, puedes alojar las fuentes localmente y empaquetar html2pdf.js dentro del proyecto para eliminar esas llamadas externas.

## Estructura basica

```text
index.html
script.js
style.css
translations.js
translations.json
templates/
```

## Personalizacion

### Marca y valores por defecto

Los valores iniciales del documento, la empresa, el logo y el branding viven en script.js.

### Textos e idiomas

Las cadenas de la interfaz viven en translations.json y la logica de traduccion en translations.js.

### Plantillas

- Los estilos de cada plantilla estan en templates/template-X.css.

## Desarrollo

Si quieres trabajar sobre el proyecto, package.json ya incluye scripts para levantar entorno local y correr pruebas:

```bash
npm test
npm run test:smoke
```

Si solo quieres usar la app, no necesitas compilar nada.

## Archivos clave

- index.html: estructura principal, formulario y preview base.
- script.js: logica de la app, persistencia, plantillas y PDF.
- style.css: layout general, responsive y editor movil.
- translations.json: textos por idioma.

