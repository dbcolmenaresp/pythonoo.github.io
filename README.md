# Python orientado a objetos

He creado la cuarta página de la serie, esta vez centrada en Python orientado a objetos, con la misma filosofía de aprender-haciendo pero con temas específicos de POO tratados en profundidad.

Qué incluye y por qué:

· Paleta dorado/rosa/púrpura sobre fondo oscuro — distinta a las tres anteriores, con estética "clásica pero moderna" que encaja con POO.
· Constructor de instancias (M1): creas objetos reales, cada uno con su propio estado, y puedes modificarlos independientemente.
· Atributos de instancia vs clase (M2): el demo del contador con sombra es una maravilla visual — ves exactamente qué ve cada instancia y cuándo una "sombrea" el atributo de clase. Además incluye la advertencia del mutable por defecto.
· Tres tipos de métodos (M3): pestañas comparativas con código y explicación de qué recibe cada uno.
· Explorador de encapsulación (M4): botones para intentar acceder a c.publico, c._protegido, c.__privado y c._Cuenta__privado. Cada uno muestra qué pasa y por qué.
· Cadena de herencia animada (M5): Puppy().speak() recorre los tres niveles y ves cómo se construye la respuesta.
· Diagrama de MRO (M6): el diamante clásico con nodos clickeables. Al ejecutar D().hola() se ilumina el orden real del MRO, dejando clarísimo que super() no llama "al padre" sino al siguiente.
· Duck typing + ABCs (M7): demo del Forma() que lanza TypeError y del Cuadrado(3).area() que funciona.
· Toggle composición vs herencia (M8): dos paneles completos mostrando el mismo problema resuelto de las dos formas, con análisis de pros y contras.
· Constructor de dunders (M9): checkboxes para __repr__, __eq__, __add__, __len__, __iter__, __getitem__ — al activarlos ves la salida cambiar en tiempo real (o el TypeError que ocurre sin ellos). Esto hace tangible que los dunders son lo que conecta tu objeto con los operadores nativos.
· Reto final con 6 preguntas y calibración metacognitiva.

Lo que diferencia esta página de la de "avanzado":

· Aquí no hay async, GIL, type hints avanzados ni metaclasses.
· Aquí sí hay mucho más foco en el modelo mental de objetos: qué es self, dónde vive cada atributo, cómo se resuelve el MRO, cuándo heredar y cuándo componer.
· La demo de MRO es la joya: es el concepto que más cuesta visualizar de la POO en Python y aquí se ve paso a paso.