# Máquina de tatuar mecatronizada: Estructura del sistema a implementar

Siguiendo con el proyecto personal mencionado previamente en la wiki, el planteamiento de la estructura del sistema comenzaría planteando qué posibles elementos podría ser posible integrar en el sistema existente de una máquina de tatuaje para llegar al prototipo deseado

Para ello primero debemos ver el diseño del que partimos y qué posible integración, cambio o modificación podemos aplicar al mismo para conseguir nuestro objetivo. Abajo quedan en comparativa dos imágenes, mostrando la de la derecha una imagen de una máquina rotativa de tatuaje, con sus partes primarias desensambladas; mientras tanto la imagen de la izquierda muestra la división total en partes de una máquina de este mismo tipo y un boceto esquemático de donde se ubicarían los elementos que pretendemos integrar para nuestro prototipo:

<p align="center">
  <img src=https://github.com/mmunozs2020/mecatronica_24_25/blob/main/media/maquina_partes_1.jpg alt="que_sensor_utilizo" width="45%">
  <img src=https://github.com/mmunozs2020/mecatronica_24_25/blob/main/media/concepto_sistema.png alt="que_sensor_utilizo" width="45%">
</p>

La idea base sería añadir al grip un sensor interno que permitiera detectar la velocidad a la que se está desplazando la parte más cercana a la aguja, o a ser posible, un punto situado a la misma altura que la punta de la aguja (la cual se introduce en el hueco central del grip a la hora de tatuar).

Otro punto a tener en cuenta es que el sistema que queremos implementar debería ser lo más rápido posible a la hora de actuar, ya que si no resultaría más inconveniente que beneficioso, con lo cual debería estar conectado directamente y no emplear comunicación inalámbrica entre sensor y regulador. Para esto podríamos utilizar a futuro algún tipo de circuito integrado en las partes 10 (grip), 4 (vaso de unión) y adaptar la conexión ya existente entre este y el motor. Igualmente, por limitaciones financieras y universitarias, cualquier prototipo creado con este diseño será simplificado y, en caso de llevarse a cabo, se hará utilizando cableado externo para no afectar a la maquinaria interna y por imposibilidad de realizar estas modificaciones complejas descritas.

## 1. Elección de un sensor

Para implementar un sistema que ajuste el voltaje de la máquina de tatuaje, y con ello la velocidad de rotación de la aguja, dependiendo de la velocidad o aceleración del trazo, lo primero a tener en cuenta es:

<p align="center">
  <img src=https://github.com/mmunozs2020/mecatronica_24_25/blob/main/media/que_sensor_utilizo.jpg alt="que_sensor_utilizo" width="30%">
</p>

Para encontrar un sensor que midiera la aceleración y/o velocidad de movimiento de la máquina había que tener en cuenta algunas consideraciones:
- Debe medirse la velocidad con respecto de un punto fijo, que en este caso ha de ser la piel de la persona a la que se está tatuando.
- No podemos dejar que la vibración de la máquina introduzca mucho ruido en las medidas tomadas, puesto que de ser así el sistema no actuaría correctamente.
- Debe poder ser suficientemente pequeño para integrarse bien en la estructura de la máquina sin aumentar su peso o reducir el agarre a unos niveles no prácticos.
- Debe poder situarse en un lugar que no se obstruya con el agarre de quien vaya a manipular la máquina. Dicho de otro modo, no debe poder obstruirse su medición.

Ante todas estas características, se me ocurrieron los siguientes candidatos, cada cual con sus pros y sus contras:

| **Sensor**                | **Funcionamiento**                                                                                   |
|---------------------------|------------------------------------------------------------------------------------------------------|
| **Sensor Óptico**         | Detecta el movimiento relativo a la superficie mediante análisis de imágenes capturadas a alta velocidad. |
| **Acelerómetro**          | Mide aceleración en diferentes ejes (X, Y, Z), permitiendo calcular velocidad por integración temporal. |
| **Sensor de Proximidad o LIDAR Miniatura** | Mide distancia a la piel y usa la variación de esta distancia para determinar velocidad. |

---

## 1.1. Sensor óptico

<p align="left">
  <img src=https://raw.githubusercontent.com/mmunozs2020/mecatronica_24_25/refs/heads/main/media/sensor_optico.avif alt="que_sensor_utilizo" width="35%">
</p>

### VENTAJAS

- Alta precisión en la medición de velocidad lineal
- Compacto y ligero
- Sin contacto directo con la piel

### INCONVENIENTES

- Requiere una posición y cercanía a la piel estables
- Si en un mismo trazo su distancia a la piel varía puede dar lugar a mediciones inestables
- El agarre de la máquina puede obstruirlo en algunos casos

--- 

## 1.2. Acelerómetro

<p align="left">
  <img src=https://github.com/mmunozs2020/mecatronica_24_25/blob/main/media/acelerometro.jpeg alt="que_sensor_utilizo" width="35%">
</p>

### VENTAJAS

- Fácil de integrar en el sistema, ya que no puede ser opacado por acción del tatuador
- Puede medir movimientos rápidos y lentos y cambios de velocidad
- Alta compatibilidad con cualquier microcontrolador o actuador adicional en muchos casos

### INCONVENIENTES

- Solo mide cambios en velocidad (necesita integración para calcular la velocidad real)
- La vibración de la máquina puede afectar más e introducir ruido indeseado en las medidas

--- 

## 1.3. Sensor de Proximidad (mini LIDAR)

<p align="left">
  <img src=https://github.com/mmunozs2020/mecatronica_24_25/blob/main/media/sensor_proximidad.jpg alt="que_sensor_utilizo" width="35%">
</p>

### VENTAJAS

- Alta precisión en la medición de distancia
- Ideal para superficies irregulares como la piel

### INCONVENIENTES

- Coste más elevado
- Puede ser opacado por el agarre del tatuador al emplear la máquina.
- Requiere calibración para evitar interferencias por la inclinación o rotación de la máquina

--- 

# Valoración final

Si consideramos cómo podría integrarse el sistema y priorizamos la medición de velocidades en un punto lo más cercano posible a la punta de la aguja, aunque pudiera sufrir algunos inconvenientes, lo más lógico sería emplear un **sensor de tipo óptico**, situado en la parte casi central del grip, cercano al orificio de sujeción donde va introducida la aguja, y orientado de tal manera que apunte a un punto lo más cercano posible a la punta de la aguja. 

Dado que un cartucho estándar tiene unas medidas fijas de ancho y largo, y para la mayoría de máquinas de tatuaje comerciales se mantienen sin importar la marca que se use, podremos tomar un ángulo de apuntado fijo para dicho sensor una vez que determinemos la ubicación en que lo queremos poner.