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

Ahora puedes reproducir cada demostración directamente desde esta página, sin salir del portafolio. Selecciona el botón de reproducción del video que quieras consultar.

<style>
.arduino-video-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 22px;
  margin: 24px 0 36px;
}
.arduino-video-card {
  min-width: 0;
  overflow: hidden;
  border: 1px solid #d8dee8;
  border-radius: 14px;
  background: var(--body-background-color, #fff);
  color: var(--body-text-color, #333);
  box-shadow: 0 3px 12px rgba(0,0,0,.08);
}
.arduino-evidence-pair {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  padding: 10px;
  align-items: stretch;
}
.arduino-video-frame, .arduino-photo-frame {
  min-width: 0;
  aspect-ratio: 4 / 3;
  overflow: hidden;
  border-radius: 9px;
  background: #111;
}
.arduino-video-frame { position: relative; }
.arduino-video-frame iframe {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  border: 0;
}
.arduino-photo-frame {
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f2f4f7;
}
.arduino-photo-frame img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}
.arduino-video-title {
  padding: 10px 14px 14px;
  font-size: 1.05rem;
  font-weight: 650;
}
@media (max-width: 700px) {
  .arduino-video-grid { grid-template-columns: 1fr; gap: 16px; }
}
@media (max-width: 420px) {
  .arduino-evidence-pair { grid-template-columns: 1fr; }
  .arduino-video-frame, .arduino-photo-frame { aspect-ratio: 16 / 10; }
}
</style>

<div class="arduino-video-grid">
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/b2AUoM6FkS0" title="Video de la práctica Arduino 1" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/de2da04d-94ba-4737-b202-2b2beae7fd45.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 1" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 1 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/XdyXiU7rDqY" title="Video de la práctica Arduino 2" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/6b67f288-bd5a-47b6-a158-695ba8e39dfa.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 2" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 2 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/DlEZh_WnKcU" title="Video de la práctica Arduino 3" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/44a16805-53a2-41ae-904b-d7ff6e51088a.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 3" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 3 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/V2cscqv3VbU" title="Video de la práctica Arduino 4" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/6392cf56-16ae-4bdc-95a0-54894ebf9296.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 4" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 4 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/jv7Ev1Byl1w" title="Video de la práctica Arduino 5" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/bd106094-6829-45e1-bda4-257c451fb783.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 5" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 5 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/PLuUSVUjaHk" title="Video de la práctica Arduino 6" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/bcd09f01-60a4-46f5-9b85-f9d6e400e6cf.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 6" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 6 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/moYpMHzGU_g" title="Video de la práctica Arduino 7" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/7e5cb917-e8c5-43af-bdd5-fc0baec77e4c.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 7" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 7 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/WWrpnrMtXHs" title="Video de la práctica Arduino 8" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/7db3fbda-ce39-4668-8ce8-2a46087996cd.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 8" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 8 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/qXWRmRftuIQ" title="Video de la práctica Arduino 9" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/43eb4017-a823-4c22-8c53-c55e98d4a006.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 9" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 9 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/T3hzDTyKJ24" title="Video de la práctica Arduino 10" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/616a71a7-4e19-4d23-b4a2-78e14064bd7b.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 10" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 10 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/TabCqq8M2CU" title="Video de la práctica Arduino 11" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/1462322d-aed4-4dd2-a751-a51d18b5644c.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 11" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 11 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/AFB-vfmKFjY" title="Video de la práctica Arduino 12" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/ef67cb1a-5e2d-42f0-bc38-898e132a7aff.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 12" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 12 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/qQFGd2Q0RAA" title="Video de la práctica Arduino 13" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/4f5abf6b-9c53-4cd9-a1cc-484ac9699788.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 13" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 13 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/pdWQZoPJzDA" title="Video de la práctica Arduino 14" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/89d35989-5294-485a-a927-1054f9d2c010.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 14" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 14 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/LUsamHp4R0k" title="Video de la práctica Arduino 15" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/91296962-055c-4520-bfe5-b2e49564fce1.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 15" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 15 · Video y circuito</div>
  </div>
  <div class="arduino-video-card">
    <div class="arduino-evidence-pair">
      <div class="arduino-video-frame">
        <iframe src="https://www.youtube-nocookie.com/embed/OMg4b4jJUrE" title="Video de la práctica Arduino 16" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
      </div>
      <div class="arduino-photo-frame">
        <img src="{{ '/59d690df-2821-4a4d-88a9-a7c468bf0b80.jpg' | relative_url }}" alt="Fotografía real del circuito Arduino de la práctica 16" loading="lazy">
      </div>
    </div>
    <div class="arduino-video-title">Arduino 16 · Video y circuito</div>
  </div>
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
