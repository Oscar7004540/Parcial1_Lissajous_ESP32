# PARCIAL 1 — FIGURA CASA + ÁRBOL

### Implementación mediante ESP32 y osciloscopio en modo XY

**Universidad Militar Nueva Granada**

---

## 1. Descripción del proyecto

En este proyecto se realizó el diseño e implementación de una figura correspondiente a una casa acompañada de un árbol, utilizando una ESP32 y un osciloscopio digital configurado en modo XY.

La figura fue construida mediante coordenadas en los ejes X y Y. La ESP32 genera las señales correspondientes a cada eje mediante sus salidas DAC, mientras que el osciloscopio representa visualmente la trayectoria generada.

El objetivo fue comprobar experimentalmente cómo es posible generar una figura gráfica mediante señales eléctricas y visualizarla utilizando la representación XY de un osciloscopio.

---

## 2. Objetivo

Diseñar e implementar una figura de CASA + ÁRBOL mediante la generación de señales X-Y utilizando una ESP32 y visualizar el resultado en un osciloscopio configurado en modo XY.

---

## 3. Materiales y herramientas

| Elemento                             | Función                                   |
| ------------------------------------ | ----------------------------------------- |
| ESP32                                | Generación de las señales X y Y           |
| Osciloscopio Tektronix TBS 1102B-EDU | Visualización de la trayectoria           |
| Arduino IDE                          | Programación de la ESP32                  |
| Salidas DAC                          | Generación de los niveles analógicos      |
| Cables de conexión                   | Conexión entre la ESP32 y el osciloscopio |

---

## 4. Funcionamiento del sistema

El sistema utiliza dos salidas DAC de la ESP32 para generar las coordenadas de la figura.

| Salida  | Función      |
| ------- | ------------ |
| GPIO 25 | Coordenada X |
| GPIO 26 | Coordenada Y |

El funcionamiento general puede representarse de la siguiente manera:

```text
                    ESP32
                      |
              +-------+-------+
              |               |
           GPIO 25         GPIO 26
              |               |
              X               Y
              |               |
              +-------+-------+
                      |
                      v
              OSCILOSCOPIO
                  MODO XY
                      |
                      v
               CASA + ÁRBOL
```

En el modo XY del osciloscopio, una señal controla la posición horizontal y la otra controla la posición vertical. Al variar ambas señales simultáneamente se obtiene la trayectoria correspondiente a la figura.

---

## 5. Conversión de coordenadas

El programa utiliza coordenadas normalizadas aproximadamente entre -1 y +1.

Sin embargo, el DAC de la ESP32 utiliza valores entre 0 y 255. Por esta razón, el programa realiza una conversión de las coordenadas antes de enviarlas a las salidas.

Las expresiones utilizadas son:

```text
X = (x + 1) × 127.5
Y = (y + 1) × 127.5
```

La correspondencia aproximada es:

| Coordenada | Valor del DAC |
| ---------: | ------------: |
|         -1 |             0 |
|          0 |           128 |
|         +1 |           255 |

Esto permite transformar las coordenadas utilizadas para construir la figura en los valores que necesita la salida DAC.

---

## 6. Interpolación de la trayectoria

Para construir las diferentes líneas de la figura se utiliza interpolación lineal entre un punto inicial y un punto final.

La función utilizada en el programa es:

```cpp
void linea(float x1, float y1, float x2, float y2, int pasos = 80)
```

La interpolación se realiza mediante las expresiones:

[
x=x_1+(x_2-x_1)t
]

[
y=y_1+(y_2-y_1)t
]

donde (t) varía entre 0 y 1.

La función genera diferentes puntos intermedios entre las coordenadas iniciales y finales. De esta manera se obtiene una trayectoria más continua en la representación del osciloscopio.

---

## 7. Construcción de la casa

La casa se construye a partir de diferentes elementos geométricos.

Los principales elementos utilizados son:

* Rectángulo para las paredes.
* Triángulo para el techo.
* Rectángulo para la puerta.
* Rectángulos para las ventanas.
* Líneas para las divisiones de las ventanas.
* Rectángulo para la chimenea.

El código contiene funciones específicas para facilitar la construcción de estos elementos:

```cpp
linea()
rectangulo()
triangulo()
cruzVentana()
dibujarCasa()
```

---

## 8. Construcción del árbol

El árbol se construye mediante diferentes trayectorias y figuras geométricas.

Se incluyen:

* Tronco.
* Raíces.
* Ramas.
* Copa inferior.
* Copa media.
* Copa superior.
* Parte superior del árbol.
* Detalles internos.

La función principal utilizada para su construcción es:

```cpp
dibujarArbol()
```

De esta manera, la casa y el árbol son generados mediante una secuencia de coordenadas que posteriormente son enviadas a los canales X y Y.

---

## 9. Código fuente

El código utilizado para la implementación se encuentra disponible en este repositorio:

**oscilloscope_simple.ino**

El programa contiene las funciones encargadas de:

1. Convertir las coordenadas.
2. Generar puntos.
3. Interpolar las trayectorias.
4. Construir rectángulos.
5. Construir triángulos.
6. Dibujar la casa.
7. Dibujar el árbol.
8. Enviar los valores a las salidas DAC de la ESP32.

---

## 10. Implementación en el osciloscopio

Para visualizar la figura se utilizó un osciloscopio digital Tektronix TBS 1102B-EDU configurado en modo XY.

La configuración utilizada permite que una señal controle el eje X y la otra controle el eje Y.

La figura obtenida experimentalmente se muestra a continuación.

![Figura CASA + ÁRBOL](./imagen_osciloscopio.jpeg)

**Figura 1. Representación de la figura CASA + ÁRBOL en el osciloscopio.**

---

## 11. Video de funcionamiento

El siguiente enlace contiene el video de la implementación física de la figura:

**[Ver video de funcionamiento](https://drive.google.com/file/d/18KmOzsF0jjfg7pjgpgDxjZ9iKrQ28Acn/view?usp=drive_link)**

El video muestra la representación de la figura CASA + ÁRBOL utilizando la ESP32 y el osciloscopio en modo XY.

---

## 12. Resultados

Se logró generar y visualizar correctamente la figura CASA + ÁRBOL mediante las dos señales analógicas producidas por la ESP32.

La configuración del osciloscopio en modo XY permitió representar las coordenadas X-Y como una trayectoria gráfica. La utilización de interpolación permitió generar puntos intermedios entre las coordenadas principales, obteniendo una representación continua de las diferentes líneas de la figura.

La fotografía y el video incluidos en este repositorio presentan la evidencia de la implementación física realizada.

---

## 13. Conclusiones

La práctica permitió comprobar experimentalmente la generación de una representación gráfica mediante señales X-Y utilizando una ESP32.

La utilización de las salidas DAC permitió transformar los valores calculados por el programa en señales que pudieron ser representadas mediante el osciloscopio en modo XY.

Además, la interpolación lineal facilitó la generación de trayectorias continuas para construir los diferentes elementos de la figura.

Finalmente, se logró implementar y visualizar la figura CASA + ÁRBOL mediante la ESP32 y el osciloscopio digital.

---

## 14. Archivos del proyecto

| Archivo                    | Descripción                                        |
| -------------------------- | -------------------------------------------------- |
| `oscilloscope_simple.ino`  | Código fuente utilizado en la ESP32                |
| `imagen_osciloscopio.jpeg` | Evidencia de la figura obtenida en el osciloscopio |
| `README.md`                | Documentación del proyecto                         |

---

**Parcial 1 — Implementación de figura CASA + ÁRBOL**

**ESP32 | DAC | Interpolación | Osciloscopio XY**

