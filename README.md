# Simulación de Cajeros Bancarios

## Descripción del Proyecto

Este proyecto desarrolla una simulación de eventos discretos para analizar el desempeño de los cajeros de una entidad bancaria durante una jornada de atención de ocho horas.

El objetivo principal es evaluar diferentes configuraciones de asignación de cajeros entre operaciones de retiro y consignación/pago, con el fin de identificar la alternativa que minimice los tiempos de espera de los usuarios y mejore la utilización de los recursos disponibles.

La simulación fue implementada en Python utilizando la biblioteca SimPy y se basa en modelos de colas tipo M/M/1, donde tanto los tiempos de llegada como los tiempos de servicio siguen distribuciones exponenciales.

---

## Objetivos

* Simular el funcionamiento de los cajeros bancarios durante una jornada laboral.
* Analizar el comportamiento de usuarios con diferentes tiempos de atención.
* Comparar escenarios de distribución de cajeros para retiros y pagos.
* Evaluar los tiempos promedio de espera y atención.
* Determinar si es necesario incorporar un nuevo cajero para mejorar el servicio.

---

## Metodología

El sistema fue modelado mediante simulación de eventos discretos considerando:

* Usuarios de retiro y usuarios de pago.
* Diferentes categorías de clientes según su velocidad de atención:

  * Rápido
  * Normal
  * Lento
  * Muy lento
* Tiempos de llegada y servicio con distribución exponencial.
* Múltiples réplicas de simulación para obtener resultados más representativos.

---

## Herramientas Utilizadas

* Python 3
* SimPy
* Pandas
* NumPy
* Google Colab

---


## Resultados Analizados

La simulación permite responder las siguientes preguntas:

1. ¿Cuál cajero presenta el menor y mayor tiempo promedio de atención?
2. ¿Cuál es el promedio de usuarios de cada tipo?
3. ¿Cuál réplica registró la menor cantidad de usuarios?
4. ¿Es necesario incorporar un nuevo cajero?
5. ¿Cuál distribución de cajeros entre retiros y pagos es la más eficiente?

---

## Conclusiones Generales

Los resultados obtenidos permiten identificar la configuración más eficiente para la distribución de cajeros y evaluar la necesidad de ampliar la capacidad del sistema cuando los tiempos de espera superan niveles aceptables.

Asimismo, se evidencia el impacto que tienen los usuarios lentos y muy lentos sobre la congestión del sistema y la calidad del servicio prestado.


