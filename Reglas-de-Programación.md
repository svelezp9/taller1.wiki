# Models
* (i) Comentar al inicio del modelos los atributos que tenga este, explicando que es cada uno.
* (ii) Crear Setters y Getters para cada atributo del modelo, incluir las relaciones con otros modelos.
* (iii) Si es pertinente, usar validaciones en el modelo. Ej: Si para guardar un objeto de este modelo se requiere verificar campos realizar la validación en el modelo.
# web.php
* (i) Las rutas en el archivo solo deben redireccionar a los métodos en los controladores, no deben tener ninguna otra lógica.
* (ii)Las rutas pertenecientes a secciones distintas(Admin) deben ir separadas con el middleware correspondiente.
# views
* (i) Las vistas deben extender del layout correspondiente al nivel de la aplicación en donde esté.(Si está en admin entonces usa el layout de admin, y lo mismo para un usuario normal).
* (ii) Todas las vistas deben ser blade.
* (iii) Nunca Abrir una etiqueta @php en la vista, buscar una mejor estrategia.
* (iV) No debe aparecer código php en las vistas, tipo echo.
# Controladores
* (i) Para enviar multiple datos a una vista, usar un arreglo ej: $viewData[key] = value
