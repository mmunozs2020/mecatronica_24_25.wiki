# Tatuaje y Mecatrónica

## Introducción

Aprovechando la asignatura de Mecatrónica, además del proyecto en grupo Mano de Zeus que estoy realizando con algunos compañeros, me gustaría dejar aquí algunos aportes de un pequeño proyecto personal que me he planteado relacionado con el mundo de la mecánica principalmente. 

El presente proyecto busca unir el arte del tatuaje con la ingeniería, desarrollando un concepto que integre principios de mecatrónica para optimizar y mejorar el proceso de tatuado. La idea central se basa en el diseño conceptual de una **máquina de tatuaje inteligente**, capaz de ajustar dinámicamente el voltaje aplicado a la aguja en función de la velocidad del trazo realizado.

<p align="center">
  <img src=https://github.com/mmunozs2020/mecatronica_24_25/blob/main/media/portada_tatuaje_y_mecatronica.jpg alt="portada-t-m" width="85%">
</p>

Partiendo de los conocimientos que tengo acerca del mundo del tatuaje, puedo decir de manera personal que una de las cosas que más debe tenerse en cuenta a la hora de realizar un tatuaje, es el daño que se le hace a la piel. Incluso un profesional con décadas de experiencia puede tener alguna vez ciertas dificultades ajustando la velocidad a la que realiza una pieza, debido a la profundidad que necesite la aguja o el voltaje de la misma. El proyecto planteado pretendería solucionar aquellos posibles problemas que pueda ofrecer el desajuste entre un voltaje y la velocidad necesaria para que no se dañe la piel con el mismo.

La idea a realizar contempla la implementación de sensores y mecanismos de control que permitan regular las **revoluciones por minuto (RPM)** de la aguja, ajustándolas a la velocidad del movimiento de la mano del tatuador. De esta forma, se evitaría parte del daño realizado a la piel a la hora de realizar distintos tipos de trazos, siendo esta regulación un apoyo y no una automatización total del proceso.

Este sistema pretende lograr los siguientes beneficios:
- Reducir el daño a la piel en trazos lentos y delicados mediante una disminución o aumento controlado del voltaje cuando sea necesario.
- Asegurar líneas más firmes y consistentes en trazos rápidos mediante un aumento sutil del voltaje.
- Proporcionar una experiencia más precisa y cómoda tanto para el tatuador como para el cliente.

El diseño del sistema lo realizaré para una máquina *rotativa*, debido a que es el tipo de máquina con la que más estoy familiarizado.

<p align="center">
  <img src=https://github.com/mmunozs2020/mecatronica_24_25/blob/main/media/maquina_partes_1.jpg alt="maquina-partes-1" width="85%">
</p>

## Objetivos del Proyecto

Aunque puede ser difícil conseguir un producto final que pueda ser probado a modo de presentación del proyecto personal, trataré de implementar un prototipo lo más cercano posible utilizando una máquina adaptada, tratando de hacer que funcione con una punta de bolígrafo en lugar de una aguja. A lo largo de este proyecto iré tratando y completando los siguientes puntos:

1. Diseño de un prototipo conceptual de una máquina de tatuaje con ajuste dinámico del voltaje.
2. Elección e integración un sensor que permita medir la velocidad del trazo.
3. Implementación de un sistema de control que ajuste las RPM de la aguja según las condiciones de trabajo.
4. Propuesta de soluciones accesibles para el diseño, considerando viabilidad técnica y económica.
