Gestión de los Mercadillos Navideños de Sevilla
Sevilla es una ciudad en la que, durante las fiestas navideñas, se organizan numerosos mercadillos y eventos para celebrar la Navidad. Cada año, el Ayuntamiento organiza diferentes actividades, como talleres de decoración, espectáculos infantiles, actuaciones musicales y puestos de venta de productos artesanales.

La organización de estos mercadillos requiere gestionar un gran volumen de información relacionada con los espacios donde se celebran, los puestos comerciales, los artesanos, los productos que se venden y los responsables de las actividades.

Por este motivo, se desea diseñar una base de datos para gestionar los mercadillos navideños de Sevilla.

Para ello, se dispone de información sobre los espacios navideños, los puestos comerciales, los artesanos, los productos, los trabajadores y los coordinadores responsables de la organización.

Descripción de los datos
Cada espacio navideño cuenta con un identificador que lo distingue de manera unívoca, un nombre, un atributo dirección (formado a su vez por una población, una calle y un número) y una capacidad máxima de visitantes.

Cada producto navideño vendrá identificado por un código, un nombre y un precio. Además, será necesario conocer su categoría. Este atributo solo podrá tener los siguientes valores: decoración, alimentación, juguetes, artesanía, iluminación y regalos.

De cada puesto comercial, se conoce su nombre, especialidad y presupuesto. El presupuesto puede contener números reales.

Se tienen datos personales acerca de los trabajadores (nombre, DNI, teléfono y fecha de nacimiento) y también interesa conocer las tareas que son capaces de realizar, como atención al público, empaquetado, decoración o elaboración de productos.

De cada artesano se guarda su nombre, DNI, fecha y lugar de nacimiento y fecha de inicio de su actividad profesional.

Con respecto al coordinador, también es necesario guardar información de tipo personal, además de sus años de experiencia y los puestos comerciales que coordina.

Una persona puede desempeñar cualquiera de estas tres funciones a la vez: trabajador, artesano y coordinador.

Cuando se celebra una jornada navideña, se conoce su nombre, la fecha y la hora de celebración, el espacio navideño donde tiene lugar, la lista de productos que se ofrecen y el puesto comercial que participa, así como el coordinador, los artesanos y los trabajadores asignados.

Las fechas se almacenarán en el formato DD/MM/AAAA.

Restricciones semánticas
Las restricciones semánticas que se observan son las siguientes:

Identificación de productos: Para cada artesano, los productos que elabora serán identificados mediante un código secuencial (1, 2, 3, …).

Asignación de trabajadores: Un trabajador puede participar en un solo puesto comercial.

Restricción de calendario: Un producto no podrá ponerse a la venta los lunes, ya que los espacios navideños permanecerán cerrados ese día por descanso del personal.