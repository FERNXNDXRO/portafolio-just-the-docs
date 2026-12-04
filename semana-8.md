---
layout: default
title: "CNC · Proyecto final"
nav_order: 10
---

# CNC · Proyecto final

<div class="cnc-hero">
  <div class="cnc-kicker">PRÁCTICA DE FABRICACIÓN DIGITAL</div>
  <h2>Del ensamble mecánico al trazado automatizado</h2>
  <p>Construcción de un plotter CNC cartesiano de tres ejes con motores paso a paso NEMA, control GRBL y programación mediante G-code.</p>
</div>

<div class="cnc-team">
  <div class="cnc-team-heading">
    <span class="cnc-team-label">TRABAJO COLABORATIVO</span>
    <h3>Integrantes del equipo</h3>
    <p>Práctica desarrollada en equipo por:</p>
  </div>
  <div class="cnc-team-members">
    <div><span>01</span><strong>Emiliano Gutiérrez Ruiz</strong></div>
    <div><span>02</span><strong>Diego Castro Benavides</strong></div>
    <div><span>03</span><strong>Irving Fernando Rodriguez Ortega</strong></div>
  </div>
</div>

## 1. Objetivo de la práctica

El objetivo fue construir y poner en funcionamiento una máquina CNC cartesiana de tres ejes capaz de desplazar una herramienta de dibujo de manera controlada. Para ello se integraron la estructura mecánica, los motores paso a paso NEMA, el sistema electrónico de control y el software encargado de enviar las instrucciones de movimiento.

La actividad se realizó tomando como referencia el **manual de CNC del profesor**, que describe la misma arquitectura de plotter cartesiano. El trabajo del equipo consistió en ensamblar la máquina, integrar sus componentes, realizar pruebas de movimiento y ajustar el programa hasta obtener el trazado de un cuadrado.

<figure class="cnc-wide-figure">
  <img src="{{ '/assets/img/semana-8/01-laboratorio-y-contexto.jpg' | relative_url }}" alt="Área de laboratorio donde se desarrolló el montaje de la CNC" loading="lazy">
  <figcaption><strong>Contexto de la práctica.</strong><br>El montaje y las pruebas se realizaron en el espacio de trabajo del laboratorio, utilizando las herramientas y los equipos disponibles para construir y revisar el plotter CNC.</figcaption>
</figure>

<div class="cnc-reference">
  <strong>Documento de referencia</strong><br>
  <a href="https://hubergiron.github.io/cnc/" target="_blank" rel="noopener">Manual CNC del profesor · CNC Plotter</a>
  <span>Se siguió la arquitectura y el flujo de trabajo indicados en el manual, documentando aquí el montaje y las pruebas realizadas por nuestro equipo.</span>
</div>

## 2. Componentes y materiales

La máquina se compone de módulos mecánicos y electrónicos que trabajan en conjunto. En las fotografías se identifican perfiles de aluminio, guías y varillas lineales, husillo, soportes, una base de trabajo, motores NEMA y la electrónica de control.

<div class="cnc-grid">
  <figure>
    <img src="{{ '/assets/img/semana-8/02-componentes-y-herramientas.jpg' | relative_url }}" alt="Componentes mecánicos y herramientas organizados para el armado" loading="lazy">
    <figcaption><strong>Preparación de componentes.</strong><br>Se organizaron perfiles, varillas, soportes, tornillería, fuente de alimentación y herramientas necesarias para realizar el ensamble.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/semana-8/04-piezas-y-subensambles.jpg' | relative_url }}" alt="Subensambles y piezas de la estructura CNC" loading="lazy">
    <figcaption><strong>Piezas y subensambles.</strong><br>Se identificaron las piezas que forman los carros, soportes y sistemas de guiado antes de integrarlos a la estructura principal.</figcaption>
  </figure>
</div>

### Elementos principales

| Subsistema | Elementos identificados | Función |
|:--|:--|:--|
| Estructura | Perfiles de aluminio y escuadras | Mantener la geometría y rigidez del equipo. |
| Guiado | Varillas, guías y rodamientos lineales | Mantener el desplazamiento de los carros en una trayectoria recta. |
| Transmisión | Banda dentada y husillo | Convertir el giro del motor en movimiento lineal. |
| Eje de herramienta | Soporte vertical y mecanismo de elevación | Posicionar el lápiz sobre la superficie de dibujo. |
| Accionamiento | Motores paso a paso NEMA | Producir los movimientos controlados de los ejes. |
| Control | Arduino, CNC Shield y drivers | Interpretar las señales de movimiento y accionar los motores. |
| Alimentación | Fuente de corriente directa | Suministrar energía al sistema de accionamiento. |

## 3. Ensamble de la estructura mecánica

Se comenzó con el armado del bastidor utilizando perfiles de aluminio. Después se incorporaron las guías lineales y los carros que permiten el desplazamiento de la máquina. El montaje requiere conservar la alineación entre los elementos, ya que cualquier inclinación o desajuste puede generar fricción y afectar el recorrido.

<div class="cnc-grid">
  <figure>
    <img src="{{ '/assets/img/semana-8/03-ensamble-en-equipo.jpg' | relative_url }}" alt="Trabajo en equipo durante el ensamble de la CNC" loading="lazy">
    <figcaption><strong>Armado colaborativo.</strong><br>El equipo trabajó en la unión de los perfiles y en la colocación de los elementos mecánicos, verificando la posición de las piezas durante el montaje.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/semana-8/05-husillo-guias-y-carro.jpg' | relative_url }}" alt="Conjunto mecánico con husillo, guías y carro lineal" loading="lazy">
    <figcaption><strong>Guiado y transmisión por husillo.</strong><br>Se montó el conjunto de varillas guía, soportes y husillo que transforma el giro del motor en el desplazamiento lineal de la plataforma.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/semana-8/06-estructura-y-motor-nema.jpg' | relative_url }}" alt="Estructura de aluminio y motor paso a paso NEMA" loading="lazy">
    <figcaption><strong>Estructura y accionamiento.</strong><br>Se integró el motor paso a paso NEMA al bastidor para transmitir el movimiento al mecanismo correspondiente.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/semana-8/07-eje-z-y-montaje-de-herramienta.jpg' | relative_url }}" alt="Eje vertical y soporte para la herramienta de dibujo" loading="lazy">
    <figcaption><strong>Montaje del eje Z.</strong><br>Se instaló el módulo vertical que sostiene la herramienta de dibujo y permite acercarla o separarla de la superficie de trabajo.</figcaption>
  </figure>
</div>

### Organización de los ejes

La CNC utiliza tres ejes cartesianos:

- **Eje X:** desplaza el conjunto transversalmente.
- **Eje Y:** mueve la plataforma de trabajo a lo largo de la base.
- **Eje Z:** controla la altura del soporte del lápiz.

En el diseño de referencia, los mecanismos de transmisión se distribuyen según las necesidades de cada eje: banda dentada, husillo y mecanismo de piñón-cremallera. Las guías lineales cumplen una función diferente a la transmisión: mantienen recto y estable el movimiento.

## 4. Motores NEMA y sistema electrónico

Para accionar los ejes se utilizaron motores paso a paso NEMA. Cada motor recibe señales de control a través de su driver, que regula la energización de las bobinas y permite convertir los pulsos del controlador en desplazamientos graduales.

El montaje electrónico se basa en una tarjeta Arduino con una CNC Shield y módulos drivers para los motores. La computadora se comunica con el controlador mediante USB, mientras que la fuente de alimentación suministra energía al sistema de potencia.

<div class="cnc-grid">
  <figure>
    <img src="{{ '/assets/img/semana-8/08-cnc-shield-y-drivers.jpg' | relative_url }}" alt="CNC Shield con drivers para los motores paso a paso" loading="lazy">
    <figcaption><strong>Tarjeta de control y drivers.</strong><br>Se montaron los drivers en la CNC Shield para recibir las señales del controlador y gestionar el movimiento de los motores NEMA.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/semana-8/09-cableado-y-conjunto-electronico.jpg' | relative_url }}" alt="Cableado y electrónica integrados en el montaje CNC" loading="lazy">
    <figcaption><strong>Integración electrónica.</strong><br>Se organizaron las conexiones entre la tarjeta de control, los motores y la alimentación para integrar la parte electrónica con la estructura mecánica.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/semana-8/10-detalle-motor-y-transmision.jpg' | relative_url }}" alt="Detalle del motor paso a paso y transmisión mecánica" loading="lazy">
    <figcaption><strong>Motor y transmisión.</strong><br>La imagen muestra el acoplamiento del motor con el mecanismo que transmite el movimiento hacia el eje.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/semana-8/12-vista-general-cnc-y-computadora.jpg' | relative_url }}" alt="CNC ensamblada junto con la computadora de trabajo" loading="lazy">
    <figcaption><strong>Integración del equipo.</strong><br>Se observa la CNC montada junto con la computadora utilizada para preparar y enviar las instrucciones de movimiento.</figcaption>
  </figure>
</div>

## 5. Configuración y control mediante GRBL y OpenBuilds CONTROL

Una vez integrado el hardware, se conectó el controlador a la computadora y se utilizó **OpenBuilds CONTROL** como interfaz para comunicarse con GRBL. Desde el programa se pueden verificar los ejes, establecer incrementos de movimiento y enviar archivos G-code.

En las pruebas se revisó que los movimientos correspondieran a los ejes X, Y y Z. También se trabajó con incrementos pequeños para comprobar el desplazamiento y evitar que la máquina recorriera una distancia mayor a la deseada mientras se ajustaba el programa.

<figure class="cnc-wide-figure">
  <img src="{{ '/assets/img/semana-8/11-openbuilds-control-y-jog.jpg' | relative_url }}" alt="Interfaz OpenBuilds CONTROL con controles de movimiento y vista previa" loading="lazy">
  <figcaption><strong>Configuración y control desde OpenBuilds.</strong><br>La captura muestra OpenBuilds CONTROL conectado al puerto COM3, los controles de movimiento manual (jog), las coordenadas de los ejes y la vista previa de la trayectoria.</figcaption>
</figure>

## 6. Programación de la trayectoria con G-code

El G-code contiene las instrucciones que determinan la trayectoria que seguirá la herramienta. Para esta práctica se preparó una secuencia de movimientos lineales en el plano XY, con coordenadas para recorrer los lados de un cuadrado.

En la captura del programa se observan comandos de preparación y movimiento, entre ellos:

| Comando | Función dentro del programa |
|:--|:--|
| `G21` | Trabajar con unidades en milímetros. |
| `G90` | Utilizar coordenadas absolutas. |
| `G17` | Seleccionar el plano XY. |
| `G94` | Interpretar el avance por minuto. |
| `G54` | Utilizar el sistema de coordenadas de trabajo. |
| `G1` | Ejecutar un movimiento lineal con avance controlado. |
| `M30` | Finalizar el programa. |

El tamaño de la figura se fue ajustando mediante pruebas. Esto permitió detectar que la distancia programada debía corresponder al desplazamiento real de la máquina y que la velocidad de avance también influye en el comportamiento del sistema.

## 7. Montaje del lápiz y pruebas de trazado

Para comprobar el funcionamiento como plotter, se colocó un lápiz en el soporte del eje Z y se preparó una superficie de papel sobre la plataforma. El objetivo de esta etapa fue comprobar que los movimientos coordinados de X y Y pudieran reproducir una figura geométrica.

<div class="cnc-grid">
  <figure>
    <img src="{{ '/assets/img/semana-8/13-porta-lapiz-y-pruebas-de-trazo.jpg' | relative_url }}" alt="Lápiz sujeto al eje Z durante una prueba de trazado" loading="lazy">
    <figcaption><strong>Herramienta de dibujo.</strong><br>Se colocó el lápiz en el soporte vertical y se verificó su posición con respecto al papel antes de ejecutar la trayectoria.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/semana-8/14-cnc-con-cuadrados-de-prueba.jpg' | relative_url }}" alt="CNC con lápiz y cuadrados trazados durante las pruebas" loading="lazy">
    <figcaption><strong>Pruebas geométricas.</strong><br>Se realizaron trazos de cuadrados para observar el recorrido de la herramienta y revisar la correspondencia entre las instrucciones y el movimiento físico.</figcaption>
  </figure>
</div>

### Ajustes durante las pruebas

Durante la puesta en marcha se hicieron pruebas con distintas dimensiones. En algunos intentos el desplazamiento resultó mayor al esperado, por lo que fue necesario revisar las coordenadas del G-code y reducir progresivamente el tamaño de la figura. Este proceso ayudó a comprender la importancia de la calibración, del origen de trabajo y de la relación entre los pasos del motor y la distancia recorrida.

## 8. Videos del proceso

Los videos muestran distintas etapas del trabajo del equipo: el armado de los componentes, la preparación del sistema y las pruebas realizadas antes de obtener el resultado final.

### Proceso de ensamble

<video controls preload="metadata" playsinline class="cnc-video">
  <source src="{{ '/assets/videos/semana-8/01-proceso-de-ensamble.mp4' | relative_url }}" type="video/mp4">
  Tu navegador no puede reproducir este video.
</video>

### Trabajo en equipo

<video controls preload="metadata" playsinline class="cnc-video">
  <source src="{{ '/assets/videos/semana-8/02-trabajo-en-equipo.mp4' | relative_url }}" type="video/mp4">
  Tu navegador no puede reproducir este video.
</video>

### Pruebas y ajustes

<video controls preload="metadata" playsinline class="cnc-video">
  <source src="{{ '/assets/videos/semana-8/03-pruebas-y-ajustes.mp4' | relative_url }}" type="video/mp4">
  Tu navegador no puede reproducir este video.
</video>

## 9. Resultado final: trazado de un cuadrado

Como prueba final, se ejecutó el programa desde OpenBuilds CONTROL y la CNC realizó el recorrido con el lápiz para dibujar un cuadrado sobre el papel. Este resultado demuestra la integración de la estructura mecánica, los motores NEMA, el control electrónico y la trayectoria programada mediante G-code.

<video controls preload="metadata" playsinline class="cnc-video cnc-video-final">
  <source src="{{ '/assets/videos/semana-8/04-resultado-final-cuadrado.mp4' | relative_url }}" type="video/mp4">
  Tu navegador no puede reproducir este video.
</video>

<div class="cnc-result">
  <strong>Resultado de la práctica</strong>
  <p>La máquina completó el trazado de la figura geométrica indicada en el programa. El video anterior corresponde a la evidencia final compartida para esta actividad.</p>
</div>

## 10. Conclusión y aprendizajes

La construcción de la CNC permitió comprender cómo se relacionan los sistemas mecánicos, electrónicos y de programación dentro de una máquina automatizada. El armado de la estructura mostró la importancia de la alineación de las guías, los carros y los mecanismos de transmisión. La integración de los motores NEMA y sus drivers permitió convertir las señales del controlador en movimientos físicos de los ejes.

La programación con G-code fue una parte esencial de la práctica, ya que permitió definir la trayectoria que debía seguir el lápiz. Las pruebas de trazado también mostraron la importancia de ajustar las dimensiones, revisar el origen de trabajo y comprobar el desplazamiento real antes de ejecutar una figura.

Finalmente, el trazado del cuadrado confirmó el funcionamiento conjunto del sistema y permitió aplicar los conceptos de control numérico, movimiento cartesiano y fabricación digital en un prototipo construido por el equipo.

---

<style>
.cnc-team {
  margin: -0.5rem 0 2rem;
  padding: 1.15rem 1.35rem 1.25rem;
  border: 1px solid var(--border-color, #d9e2ec);
  border-radius: 14px;
  background: var(--code-background-color, #f5f8fb);
}
.cnc-team-heading h3 { margin: .25rem 0; }
.cnc-team-heading p { margin: .25rem 0 .85rem; opacity: .8; }
.cnc-team-label {
  color: #2c8caa;
  font-size: .7rem;
  font-weight: 800;
  letter-spacing: .15em;
}
.cnc-team-members {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 240px));
  justify-content: center;
  align-items: stretch;
  gap: .85rem;
}
.cnc-team-members div {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: .5rem;
  min-height: 112px;
  padding: 1rem .85rem;
  border: 1px solid var(--border-color, #d9e2ec);
  border-radius: 12px;
  background: var(--body-background-color, #fff);
  text-align: center;
  box-shadow: 0 4px 14px rgba(15, 23, 42, .045);
  transition: transform .18s ease, box-shadow .18s ease;
}
.cnc-team-members div:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(15, 23, 42, .09);
}
.cnc-team-members span {
  display: inline-grid;
  place-items: center;
  width: 1.75rem;
  height: 1.75rem;
  border-radius: 50%;
  color: #fff;
  background: #2c8caa;
  font-size: .72rem;
  font-weight: 800;
}
.cnc-team-members strong {
  font-size: .92rem;
  line-height: 1.35;
  text-align: center;
}
@media (max-width: 760px) {
  .cnc-team-members {
    grid-template-columns: minmax(0, 1fr);
  }
  .cnc-team-members div {
    min-height: 82px;
  }
}

.cnc-hero {
  margin: 1.25rem 0 2rem;
  padding: 1.6rem 1.7rem;
  border-radius: 16px;
  color: #fff;
  background: linear-gradient(130deg, #13243a 0%, #1d5276 58%, #287c91 100%);
}
.cnc-hero .cnc-kicker {
  font-size: .72rem;
  letter-spacing: .16em;
  font-weight: 700;
  opacity: .82;
}
.cnc-hero h2 {
  margin: .55rem 0 .6rem;
  color: #fff;
  font-size: 1.7rem;
}
.cnc-hero p {
  max-width: 760px;
  margin: 0;
  color: #eaf4f8;
  font-size: 1.02rem;
}
.cnc-reference, .cnc-result {
  margin: 1.2rem 0 1.8rem;
  padding: 1rem 1.2rem;
  border-left: 4px solid #2c8caa;
  border-radius: 8px;
  background: var(--code-background-color, #f4f7fa);
}
.cnc-reference span {
  display: block;
  margin-top: .35rem;
  font-size: .9rem;
  opacity: .82;
}
.cnc-result p { margin: .4rem 0 0; }
.cnc-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(235px, 1fr));
  gap: 1rem;
  margin: 1.2rem 0 1.8rem;
  align-items: stretch;
}
.cnc-grid figure, .cnc-wide-figure {
  margin: 0;
  padding: .7rem;
  border: 1px solid var(--border-color, #d9dee7);
  border-radius: 13px;
  background: var(--body-background-color, #fff);
  overflow: hidden;
}
.cnc-grid img {
  display: block;
  width: 100%;
  height: 245px;
  object-fit: contain;
  border-radius: 8px;
  background: #f1f3f5;
}
.cnc-grid figcaption, .cnc-wide-figure figcaption {
  padding: .7rem .25rem .2rem;
  font-size: .9rem;
  line-height: 1.5;
}
.cnc-wide-figure {
  max-width: 900px;
  margin: 1.3rem auto 1.8rem;
}
.cnc-wide-figure img {
  display: block;
  width: 100%;
  max-height: 620px;
  object-fit: contain;
  border-radius: 8px;
  background: #f1f3f5;
}
.cnc-video {
  display: block;
  width: 100%;
  max-width: 900px;
  margin: 1rem auto 2rem;
  border-radius: 13px;
  background: #101820;
}
.cnc-video-final {
  max-width: 980px;
  box-shadow: 0 8px 28px rgba(0,0,0,.13);
}
</style>
