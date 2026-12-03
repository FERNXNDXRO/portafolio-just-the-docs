---
layout: default
title: "Semana 2: Arduinos y circuitos"
nav_order: 4
---

# Semana 2: Arduinos y circuitos

Durante esta semana trabajé con **Arduino UNO y circuitos electrónicos**, realizando diferentes prácticas para conocer las funciones básicas del microcontrolador, las conexiones de los componentes y la programación mediante Arduino IDE.

# Arduino, ¿qué es?

Arduino es una plataforma de hardware y software de código abierto que permite desarrollar proyectos electrónicos mediante la programación de una placa con un microcontrolador. En estas prácticas utilicé principalmente **Arduino UNO**, realizando circuitos sencillos y comprobando su funcionamiento por medio del código.

## ¿Cómo se utiliza Arduino IDE?

Primero se conecta la placa Arduino UNO a la computadora mediante un cable USB. Después se escribe el programa o *sketch* en Arduino IDE, se verifica que el código no tenga errores y finalmente se carga a la placa para comprobar el funcionamiento del circuito.

# Lista de materiales

## Arduino UNO

Placa con el microcontrolador que ejecuta los programas y controla los componentes del circuito.

![Arduino UNO](assets/img/Tarea_1/material/a1.jpeg)

## Cable USB-A a USB-B

Se utiliza para conectar el Arduino UNO a la computadora, cargar los programas y proporcionar alimentación a la placa.

![Cable USB-A a USB-B](assets/img/Tarea_1/material/cable.jpeg)

## Protoboard

Tablero de pruebas que permite realizar conexiones de circuitos electrónicos sin necesidad de soldar.

![Protoboard](assets/img/Tarea_1/material/protoboard.jpeg)

## Jumpers

Cables utilizados para realizar las conexiones entre el Arduino, la protoboard y los diferentes componentes.

![Jumpers](assets/img/Tarea_1/material/jumpers.jpeg)

## LED

Diodo emisor de luz utilizado como indicador visual para comprobar las salidas digitales del Arduino.

![LED](assets/img/Tarea_1/material/led.jpeg)

## Resistencias

Componentes utilizados para limitar la corriente y proteger los elementos electrónicos. Se utilizaron resistencias de **1 kΩ y 220 Ω**.

![Resistencia de 1 kΩ](assets/img/Tarea_1/material/1k_ohm.jpeg) ![Resistencia de 220 Ω](assets/img/Tarea_1/material/220_ohm.jpeg)

## Display de 7 segmentos

Dispositivo formado por varios segmentos LED que permite representar números y algunos caracteres.

![Display de 7 segmentos](assets/img/Tarea_1/material/display.jpeg)

## Servomotor 9g

Motor que permite controlar la posición de su eje mediante señales enviadas desde el Arduino.

![Servomotor 9g](assets/img/Tarea_1/material/servo9g.jpeg)

## Potenciómetro

Resistencia variable utilizada para modificar un valor de entrada y controlar diferentes comportamientos del circuito.

![Potenciómetro](assets/img/Tarea_1/material/potenciometro.jpeg)

## Fuente de poder

Fuente utilizada para proporcionar alimentación eléctrica a los componentes cuando se requiere una alimentación externa.

![Fuente de poder](assets/img/Tarea_1/material/fuente.jpeg)

## Push button (NO)

Botón normalmente abierto utilizado como entrada digital para enviar una señal al Arduino al ser presionado.

![Push button](assets/img/Tarea_1/material/boton.jpeg)

# Prácticas

Realicé **16 prácticas de Arduino**, documentadas mediante videos individuales de YouTube. Cada práctica cuenta con su enlace directo para consultar la demostración.

## Videos de las prácticas

Los videos están organizados en tarjetas para que puedas identificar cada práctica fácilmente. Selecciona una miniatura para abrir su demostración en YouTube.

<style>
.arduino-video-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 22px;
  margin: 24px 0 36px;
}
.arduino-video-card {
  position: relative;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border: 1px solid #d8dee8;
  border-radius: 14px;
  background: var(--body-background-color, #fff);
  color: var(--body-text-color, #333);
  text-decoration: none !important;
  box-shadow: 0 3px 12px rgba(0,0,0,.08);
  transition: transform .18s ease, box-shadow .18s ease;
}
.arduino-video-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(0,0,0,.14);
}
.arduino-video-card img {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
.arduino-video-play {
  position: absolute;
  top: 31%;
  left: 50%;
  transform: translate(-50%, -50%);
  display: grid;
  place-items: center;
  width: 54px;
  height: 38px;
  border-radius: 11px;
  background: #e62117;
  color: white;
  font-size: 21px;
  padding-left: 3px;
}
.arduino-video-title {
  padding: 12px 14px 2px;
  font-size: 1.05rem;
  font-weight: 650;
}
.arduino-video-link {
  padding: 0 14px 13px;
  color: var(--link-color, #2867a5);
  font-size: .88rem;
}
@media (max-width: 600px) {
  .arduino-video-grid { grid-template-columns: 1fr; gap: 16px; }
}
</style>

<div class="arduino-video-grid">
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=b2AUoM6FkS0" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/b2AUoM6FkS0/hqdefault.jpg" alt="Video de la práctica Arduino 01" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 1</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=XdyXiU7rDqY" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/XdyXiU7rDqY/hqdefault.jpg" alt="Video de la práctica Arduino 02" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 2</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=DlEZh_WnKcU" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/DlEZh_WnKcU/hqdefault.jpg" alt="Video de la práctica Arduino 03" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 3</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=V2cscqv3VbU" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/V2cscqv3VbU/hqdefault.jpg" alt="Video de la práctica Arduino 04" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 4</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=jv7Ev1Byl1w" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/jv7Ev1Byl1w/hqdefault.jpg" alt="Video de la práctica Arduino 05" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 5</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=PLuUSVUjaHk" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/PLuUSVUjaHk/hqdefault.jpg" alt="Video de la práctica Arduino 06" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 6</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=moYpMHzGU_g" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/moYpMHzGU_g/hqdefault.jpg" alt="Video de la práctica Arduino 07" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 7</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=WWrpnrMtXHs" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/WWrpnrMtXHs/hqdefault.jpg" alt="Video de la práctica Arduino 08" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 8</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=qXWRmRftuIQ" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/qXWRmRftuIQ/hqdefault.jpg" alt="Video de la práctica Arduino 09" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 9</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=T3hzDTyKJ24" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/T3hzDTyKJ24/hqdefault.jpg" alt="Video de la práctica Arduino 10" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 10</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=TabCqq8M2CU" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/TabCqq8M2CU/hqdefault.jpg" alt="Video de la práctica Arduino 11" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 11</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=AFB-vfmKFjY" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/AFB-vfmKFjY/hqdefault.jpg" alt="Video de la práctica Arduino 12" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 12</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=qQFGd2Q0RAA" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/qQFGd2Q0RAA/hqdefault.jpg" alt="Video de la práctica Arduino 13" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 13</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=pdWQZoPJzDA" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/pdWQZoPJzDA/hqdefault.jpg" alt="Video de la práctica Arduino 14" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 14</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=LUsamHp4R0k" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/LUsamHp4R0k/hqdefault.jpg" alt="Video de la práctica Arduino 15" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 15</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
  <a class="arduino-video-card" href="https://www.youtube.com/watch?v=OMg4b4jJUrE" target="_blank" rel="noopener">
    <img src="https://img.youtube.com/vi/OMg4b4jJUrE/hqdefault.jpg" alt="Video de la práctica Arduino 16" loading="lazy">
    <span class="arduino-video-play" aria-hidden="true">▶</span>
    <span class="arduino-video-title">Arduino 16</span>
    <span class="arduino-video-link">Ver en YouTube ↗</span>
  </a>
</div>

## Imágenes y códigos de las prácticas

### Práctica 01 — Arduino 1

![Evidencia de la práctica 01](assets/img/Tarea_1/practicas/01.png)

```cpp
// C++ code
//
void setup()
{
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop()
{
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(LED_BUILTIN, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

### Práctica 02 — Arduino 2

![Evidencia de la práctica 02](assets/img/Tarea_1/practicas/02.png)

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
}

void loop()
{
  digitalWrite(13, HIGH);
}
```

### Práctica 03 — Arduino 3

![Evidencia de la práctica 03](assets/img/Tarea_1/practicas/03.png)

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
}

void loop()
{
  digitalWrite(13, LOW);
}
```

### Práctica 04 — Arduino 4

![Evidencia de la práctica 04](assets/img/Tarea_1/practicas/04.png)

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
}

void loop()
{
  digitalWrite(13, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(13, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

### Práctica 05 — Arduino 5

![Evidencia de la práctica 05](assets/img/Tarea_1/practicas/05.png)

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
}

void loop()
{
  digitalWrite(13, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(13, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

### Práctica 06 — Arduino 6

![Evidencia de la práctica 06](assets/img/Tarea_1/practicas/06.png)

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
}

void loop()
{
  digitalWrite(13, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(13, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

### Práctica 07 — Arduino 7

![Evidencia de la práctica 07](assets/img/Tarea_1/practicas/07.png)

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
  pinMode(12, OUTPUT);
}

void loop()
{
  digitalWrite(13, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(13, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(12, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(12, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

### Práctica 08 — Arduino 8

![Evidencia de la práctica 08](assets/img/Tarea_1/practicas/08.png)

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);
}

void loop()
{
  digitalWrite(13, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(13, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

### Práctica 09 — Arduino 9

![Evidencia de la práctica 09](assets/img/Tarea_1/practicas/09.png)

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);	//Segmento e
  pinMode(12, OUTPUT);	//Segmento d
  pinMode(10, OUTPUT);	//Segmento c
  pinMode(9, OUTPUT);	//Segmento punto
  pinMode(7, OUTPUT);	//Segmento b
  pinMode(6, OUTPUT);	//Segmento a
  pinMode(5, OUTPUT);	//Segmento f
  pinMode(4, OUTPUT);	//Segmento g
}

void loop()
{
  digitalWrite(6, HIGH);//Segmento a
  digitalWrite(7, HIGH); //Segmento b
  digitalWrite(10, HIGH); //Segmento c
  digitalWrite(12, HIGH); //Segmento d
  digitalWrite(13, HIGH); //Segmento e
  digitalWrite(5, HIGH); //Segmento f
  digitalWrite(4, HIGH); //Segmento g
  digitalWrite(9, HIGH); //Segmento punto
  delay(1000);
}
```

### Práctica 10 — Arduino 10

![Evidencia de la práctica 10](assets/img/Tarea_1/practicas/10.png)

```cpp
// C++ code
//
void setup()
{
  pinMode(13, OUTPUT);	//Segmento e
  pinMode(12, OUTPUT);	//Segmento d
  pinMode(10, OUTPUT);	//Segmento c
  pinMode(9, OUTPUT);	//Segmento punto
  pinMode(7, OUTPUT);	//Segmento b
  pinMode(6, OUTPUT);	//Segmento a
  pinMode(5, OUTPUT);	//Segmento f
  pinMode(4, OUTPUT);	//Segmento g
}

void loop()
{
    // Mostramos el numero 0
  digitalWrite(6, HIGH);//Segmento a
  digitalWrite(7, HIGH); //Segmento b
  digitalWrite(10, HIGH); //Segmento c
  digitalWrite(12, HIGH); //Segmento d
  digitalWrite(13, HIGH); //Segmento e
  digitalWrite(5, HIGH); //Segmento f
  digitalWrite(4, LOW); //Segmento g
  digitalWrite(9, LOW); //Segmento punto
  delay(1000);
  
    // Mostramos el numero 1
  digitalWrite(6, LOW);//Segmento a
  digitalWrite(7, HIGH); //Segmento b
  digitalWrite(10, HIGH); //Segmento c
  digitalWrite(12, LOW); //Segmento d
  digitalWrite(13, LOW); //Segmento e
  digitalWrite(5, LOW); //Segmento f
  digitalWrite(4, LOW); //Segmento g
  digitalWrite(9, LOW); //Segmento punto
  delay(1000);
  
    // Mostramos el numero 2
  digitalWrite(6, HIGH);//Segmento a
  digitalWrite(7, HIGH); //Segmento b
  digitalWrite(10, LOW); //Segmento c
  digitalWrite(12, HIGH); //Segmento d
  digitalWrite(13, HIGH); //Segmento e
  digitalWrite(5, LOW); //Segmento f
  digitalWrite(4, HIGH); //Segmento g
  digitalWrite(9, LOW); //Segmento punto
  delay(1000);
  
}
```

### Práctica 11 — Arduino 11

![Evidencia de la práctica 11](assets/img/Tarea_1/practicas/11.png)

```cpp
// C++ code
//

void setup()
{
  pinMode(13, OUTPUT);	//LED
  
  pinMode(8, INPUT);	//BOTON
}

void loop()
{
  digitalWrite(13, digitalRead(8)); //Escribimpos en el LED el valor del BOTON
}
```

### Práctica 12 — Arduino 12

![Evidencia de la práctica 12](assets/img/Tarea_1/practicas/12.png)

```cpp
// C++ code
//

void setup()
{
  pinMode(13, OUTPUT);	//LED1
  pinMode(8, INPUT);	//BOTON1
  
  pinMode(11, OUTPUT);	//LED2
  pinMode(2, INPUT);	//BOTON2
}

void loop()
{
  
  digitalWrite(13, digitalRead(8)); //Escribimpos en el LED1 el valor del BOTON1
  digitalWrite(11, digitalRead(2)); //Escribimpos en el LED2 el valor del BOTON2
}
```

### Práctica 13 — Arduino 13

![Evidencia de la práctica 13](assets/img/Tarea_1/practicas/13.png)

```cpp
// C++ code
//

void setup()
{
  pinMode(13, OUTPUT);	//LED
  
  pinMode(8, INPUT);	//BOTON
}

void loop()
{
  
  if (digitalRead(8) == HIGH)		//Pregunta si el boton1 esta activado
  {
    digitalWrite(13, HIGH);			//SI: encendemos el led1
  }
  else if(digitalRead(8) == LOW)	//Pregunta si el boton1 esta desactivado
  {
    digitalWrite(13, LOW);			//SI: apagamos el led1
  }
}
```

### Práctica 14 — Arduino 14

![Evidencia de la práctica 14](assets/img/Tarea_1/practicas/14.png)

```cpp
// C++ code
//

void setup()
{
  pinMode(13, OUTPUT);	//LED1
  pinMode(8, INPUT);	//BOTON1
  
  pinMode(11, OUTPUT);	//LED2
  pinMode(2, INPUT);	//BOTON2
}

void loop()
{
  
  if (digitalRead(8) == HIGH)		//Pregunta si el boton1 esta activado
  {
    digitalWrite(13, HIGH);			//SI: encendemos el led1
  }
  else if(digitalRead(8) == LOW)	//Pregunta si el boton1 esta desactivado
  {
    digitalWrite(13, LOW);			//SI: apagamos el led1
  }
  
  if (digitalRead(2) == HIGH)		//Pregunta si el boton2 esta activado
  {
    digitalWrite(11, HIGH);			//SI: encendemos el led2
  }
  else if(digitalRead(2) == LOW)	//Pregunta si el boton2 esta desactivado
  {
    digitalWrite(11, LOW);			//SI: apagamos el led2
  }
}
```

### Práctica 15 — Arduino 15

![Evidencia de la práctica 15](assets/img/Tarea_1/practicas/15.png)

```cpp
// C++ code
//

void setup()
{
  //Inicializamos puertos
  pinMode(13, OUTPUT);	//LED1
  
  pinMode(8, INPUT);	//BOTON1
  pinMode(2, INPUT);	//BOTON2
}

void loop()
  
{
  if (digitalRead(8) == HIGH || digitalRead(2) == HIGH)		//Pregunta si se cumple la condición
  {
    digitalWrite(13, HIGH);			//SI: encendemos el led1
  }
  else	//En caso contrario
  {
    digitalWrite(13, LOW);			//NO: apagamos el led1
  }

}
```

### Práctica 16 — Arduino 16

![Evidencia de la práctica 16](assets/img/Tarea_1/practicas/16.png)

```cpp
// C++ code
//

void setup()
{
  //Inicializamos puertos
  pinMode(13, OUTPUT);	//LED1
  
  pinMode(8, INPUT);	//BOTON1
  pinMode(2, INPUT);	//BOTON2
}

void loop()
{
  
  if (digitalRead(8) == HIGH && digitalRead(2) == HIGH)		//Pregunta si se cumple la condición
  {
    digitalWrite(13, HIGH);			//SI: encendemos el led1
  }
  else	//En caso contrario
  {
    digitalWrite(13, LOW);			//NO: apagamos el led1
  }

}
```


# Conclusión

Estas prácticas me permitieron conocer mejor el funcionamiento del **Arduino UNO**, sus entradas y salidas, y la manera en que el código interactúa con los componentes electrónicos. También reforcé mis conocimientos de programación y electrónica mediante la construcción y comprobación de circuitos, temas relacionados directamente con **Mecatrónica y Sistemas Ciberfísicos**.
