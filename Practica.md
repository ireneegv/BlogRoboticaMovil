----
# LOCALIZACIÓN MEDIANTE BALIZAS
----
En esta práctica, mediante balizas visuales de tipo AprilTags, debíamos autolocalizarnos en un entorno doméstico.

En cuanto a la navegación elegida, ha sido muy sencilla: en este caso se decidió que, cuando el robot perdiese la baliza, girase sobre sí mismo, y cuando la detectase, avanzase en línea recta.

Para la autolocalización se ha utilizado el algoritmo Perspective-n-Point. En este caso, se detectaban las balizas y, mediante solvePnP, se obtenían las matrices de rotación y traslación entre la cámara y la baliza. Posteriormente, se invertía la transformación y, utilizando las posiciones absolutas de las balizas almacenadas en el mapa, se combinaban ambas transformaciones para obtener la posición del robot.

Por último, se ha tenido en cuenta que, si se detectan varias balizas simultáneamente, se selecciona la más cercana, ya que proporciona una estimación más precisa.

----
# VIDEO
----



https://github.com/user-attachments/assets/d9efcaf4-0190-42be-82bc-f11e14656696




----
# AUTOR
----

Irene Garrido Vázquez
