* (i) Las rutas en el archivo web.php solo deben redireccionar a los controladores, no deben tener ninguna otra lógica.
* (ii) Las validaciones para ingresar datos deben hacerse en los modelos, más no en los controladores.
* (iii) El uso de Setters y Getters resulta obligatorio.
* (iV) Las vistas deben extender del layout correspondiente al nivel de la aplicación en donde esté.(Si está en admin entonces usa el layout de admin, y lo mismo para un usuario normal)
* (V) Todas las vistas deben ser blade
* (Vi) Nunca Abrir una etiqueta @php en la vista, buscar una mejor estrategia
* (Vii) En los modelos comentar los atributos de este y que tipo de dato es, así como también que está guardando
* (Viii) No debe aparecer código php en las vistas, tipo echo

