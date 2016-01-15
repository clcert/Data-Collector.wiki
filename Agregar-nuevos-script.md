Para agregar nuevas opciones al script principal se debe modificar el archivo `main.py`:

1. Agregar la nueva opción al parser de argumentos `parser.add_argument('--opcion', help='mensaje de ayuda', action='store_true'(omitir si se necesita pasar un parámetro), required=False)` , para obtener el valor de la opción creada se debe consultar la variable `args.nombre_opcion`

2. Agregar la ejecución del nuevo script dentro del main