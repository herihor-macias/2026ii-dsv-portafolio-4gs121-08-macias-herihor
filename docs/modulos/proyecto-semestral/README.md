# Biblioteca Universitaria: Préstamo a Domicilio

**Proyecto Semestral · Desarrollo de Software V**  
Universidad Tecnológica de Panamá · Centro Regional de Veraguas  
Facultad de Ingeniería de Sistemas Computacionales  
Licenciatura en Desarrollo y Gestión de Software  
**Profesor:** José Peralta B.  
**Período:** II Semestre 2026  

---

## Datos del Equipo

- **Equipo:** 05
- **Grupo:** 4GS121
- **Desarrollador:** Herihor Macías (`4GS121-08`)
- **Sitio publicado:** [Ver en GitHub Pages](https://herihor-macias.github.io/2026ii-dsv-proyecto-4gs121-eq05/)
- **Repositorio oficial:** [GitHub Repository](https://github.com/herihor-macias/2026ii-dsv-proyecto-4gs121-eq05)

---

## Descripción del Proyecto

Aplicación web interactiva *front-end* para la gestión y consulta del servicio de préstamo bibliotecario a domicilio de la Biblioteca Universitaria, fundamentada en el reglamento oficial de la UTP.

La aplicación permite a los usuarios:
1. **Conocer las reglas del servicio:** Explicación clara de la reserva de ejemplares para sala (`e.1`) frente a los ejemplares prestables (`e.2` en adelante), normativas de renovación y cita formal del reglamento.
2. **Consultar el catálogo en tiempo real:** Carga dinámica desde `data/catalogo.json`, con fecha de actualización, encabezados de dos niveles accesibles y marcado visual y semántico de títulos agotados.
3. **Gestionar renovaciones activas:** Carga de préstamos desde `data/cuenta.json`, cálculo dinámico de extensiones de plazo (7 días por renovación, hasta 3 veces) y deshabilitación accesible condicionada por adeudos o multas.
4. **Solicitar préstamos:** Formulario accesible con validación nativa estricta de datos del usuario, sugerencias de títulos con `datalist`, selección de ejemplar y aceptación de condiciones.
5. **Créditos:** Página de presentación del equipo y especificaciones del proyecto maquetada con CSS Grid.

---

## Tecnologías Utilizadas

- **HTML5 Semántico:** Estructuras accesibles (`header`, `nav`, `main`, `section`, `aside`, `footer`), tablas con `colgroup`, `scope` e `id`/`headers`, y formularios con validación nativa (`pattern`, `required`, `aria-describedby`).
- **CSS3 Nativo:** Enfoque *Mobile First*, sistema de variables de diseño en `:root`, modo oscuro reactivo con `prefers-color-scheme`, Flexbox, CSS Grid y pseudoclases modernas (`:has()`, `:user-invalid`). Sin frameworks externos.
- **JavaScript Moderno (ES6+):** Peticiones asíncronas con `fetch` y `async/await`, manipulación segura del DOM sin `innerHTML`, delegación de eventos (`closest()`) y parseo seguro con `DOMParser()`.
- **Datos JSON:** Consumo estructurado bajo arquitectura cliente-servidor desde archivos locales en `data/`.
- **Seguridad:** Política de Seguridad de Contenido (CSP) restrictiva mediante `<meta>` (`default-src 'self'`), enlaces externos protegidos con `rel="noopener noreferrer"`.

---

## Instrucciones para Ejecutar el Proyecto

Dado que la aplicación consume recursos locales vía peticiones HTTP (`fetch`), **no debe abrirse mediante doble clic (`file:///`)**, ya que las políticas de seguridad del navegador (CORS) bloquearán la carga de los archivos JSON y del menú.

### Opción 1: Visual Studio Code (Live Server)
1. Abre la carpeta del proyecto en VS Code.
2. Haz clic derecho sobre `docs/index.html` (o dentro de la carpeta `proyecto/`).
3. Selecciona **Open with Live Server**.
4. La aplicación se abrirá en `http://127.0.0.1:5500/`.

### Opción 2: Servidor local de Python
Si tienes Python instalado, ejecuta en tu terminal dentro de la carpeta `docs/` o `proyecto/`:
```bash
python -m http.server 8000
```
Y abre en tu navegador http://localhost:8000/.

---

## Alcance y Límites de la Solución 
Servidor estático: La aplicación corre sobre GitHub Pages (servidor puramente estático).
Persistencia en memoria: Las renovaciones de libros se ejecutan y actualizan en el DOM en tiempo real durante la sesión del usuario, pero se reinician al recargar la página (F5).
Envío de formularios: El formulario valida rigurosamente los datos en el cliente; el intento de envío a /api/prestamos produce un error esperado de servidor estático (404/405), demostrando el límite de un front-end desacoplado de un backend activo. 
