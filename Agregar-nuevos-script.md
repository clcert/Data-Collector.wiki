Para agregar nuevas opciones al script principal se debe modificar el archivo `main.py`:
1. Agregar la nueva opción 


 agregando la nueva opción `parser.add_argument('--opcion', help='mensaje de ayuda', action='store_true'(omitir si se necesita pasar un parametro), required=False)`, para obtener el valor de la opción creada se 