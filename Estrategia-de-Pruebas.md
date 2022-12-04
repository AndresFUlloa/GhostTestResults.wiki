### 1. Aplicacion Bajo Pruebas

**1.1 Nombre Aplicación:** Ghost

**1.2 Versión:** 5.19.0

**1.3 Descripción:** Ghost es una plataforma de publicación profesional de código abierto basada en una pila de tecnología moderna de Node.js, diseñada para equipos que necesitan potencia, flexibilidad y rendimiento

**1.4 Funcionalidades Core:**

* Crear Posts
* Editar Posts
* Eliminar Posts
* Listar Posts
* Filtrar Posts
* Crear Pages
* Editar Pages
* Eliminar Pages
* Lista Pages
* Filtrar Pages
* Crear Miembros
* Agregar Miembros
* Editar Miembros
* Eliminar Miembros
* Adicionar Elementos al Post y al Page
* Eliminar Elementos del post
* Ver sitio web
* Postergar publicaciones

**1.5 Diagrama de Arquitectura:**

https://ghost.org/images/docs/concepts/ghost-architecture_hu6c4bbd92be6e8f2ca966b7ab8d796eb5_275325_1000x0_resize_q100_h2_box_3.webp

**1.6 Diagrama de Contexto:**

![imagen](https://user-images.githubusercontent.com/111321436/205491256-b2c7ebed-8e7e-40f7-821a-fc3f30028712.png)

**1.7 Modelo de datos:**

https://app.genmymodel.com/api/repository/brahian/ghost-modelo-datos

**1.8 Modelo de GUI:**

https://prezi.com/view/V6JRv9wyD2lDLG3KgP0P/

### 2. Contexto de la estrategia de pruebas

**2.1 Objetivos**

1. Comprender el funcionamiento general de la aplicación bajo pruebas mediante el uso de pruebas
   exploratorias manuales, enfocadas en las funcionalidades de esta.
2. Definir los casos de prueba para las pruebas automatizadas de regresión, a partir de la información
obtenida de las pruebas exploratorias.
3. Automatizar pruebas de regresión que permitan detectar errores en la aplicación bajo pruebas.
4. Realizar las pruebas de reconocimiento mediante oráculos implícitos y con esto, decidir las horas
maquinas que se invertirán en los monkeys y rippers.

**2.2 Duración de la iteración de pruebas:**

Las pruebas se llevarán a cabo desde el 10 de Octubre – hasta el 4 de diciembre, para un total de 8 semanas.
Donde cada ingeniero trabajara un total de 12 horas semanales , dando como resultado un total de 96 horas . Un estándar (o promedio) de 12 horas por semana.

**2.3 Presupuesto de pruebas:**


**2.3.1 Recursos Humanos**

cuatro ingenieros junior. Estos ingenieros deben tener un título de pregrado en Ingeniería de sistemas o áreas relacionadas y deben contar con experiencia profesional de entre 0 a 2 años. El salario por cada ingeniero será de 16.000 - 18.000 pesos - hora , de acuerdo a experiencia y habilidades. Esta cotización se soporta en los datos obtenidos en la página talent.com, la cual se basa en más de 50 salarios publicados. Puede visitar la página aquí: [Cotización ](https://co.talent.com/salary?job=automatizador%2Bde%2Bpruebas&%3A~%3Atext=El%20salario%20automatizador%20de%20pruebas%2Cm%C3%A1s%20experimentados%20perciben%20hasta%20%2469.840)(en caso de no abrir la página, intente desde incógnito).

**2.3.2 Recursos Computacionales**

Para las **pruebas manuales** se cuenta con 3 dispositivos con las siguientes características:

<table>
  <tbody>
    <tr><td>Memoria RAM</td><td>8GB</td></tr>
    <tr><td>Almacenamiento</td><td>SSD 1TB</td></tr>
    <tr><td>Procesador</td><td>Intel Core I5 2.5GHZ</td></tr>
    <tr><td>Sistema Operativo</td><td>Windows 10</td></tr>
  </tbody>
</table>

Para las ++pruebas de Automatización se cuenta con el siguiente equipo:

<table>
  <tbody>
    <tr><td>Memoria RAM</td><td>16GB</td></tr>
    <tr><td>Almacenamiento</td><td>SSD 500 GB</td></tr>
    <tr><td>Procesador</td><td>Intel Core I7 2.5GHZ</td></tr>
    <tr><td>Sistema Operativo</td><td>Mac OS</td></tr>
  </tbody>
</table>

*2.3.3 Recursos Económicos para la contratación de servicios/personal:**

Para esta estrategia no se cuenta con recursos para contratar personal externo, únicamente se cuenta con el personal de planta (4 ingeniero de pruebas junior).

**2.4 TNT (Técnicas, Niveles y Tipos) de pruebas:**

Técnicas: Ejecución de pruebas manuales de exploración estas son determinantes , ya que al inicio no contamos con mucho detalle del funcionamiento de la aplicación. Posteriormente como producto de las pruebas manuales obtendremos los casos de prueba iniciales los cuales nos servirán para proceder a la automatización de pruebas , para ello usaremos la herramienta RIPuppet, esta nos servirá para realizar una exploración sistemática 
de cada modulo para detectar errores que se presenten en flujos de trabajo ya conocidos y detectar errores que no fueron identificados en las pruebas manuales.
Una vez la exploración sistemática haya dado sus resultados , procederemos en conjunto a realizar pruebas E2E (extremo a extremo) para evaluar el funcionamiento ya integrado de varios escenarios de prueba también apoyado por métodos de generación de datos de validación (aleatoria , pseudoaleatoria ,a priori).

También se implementara por cada inicio de ciclo de pruebas , pruebas de regresión visual , para identificar posibles cambios en la implementación del software a probar y así realizar las modificaciones pertinentes a nuestros escenarios de prueba


Nivel: Realizaremos pruebas de Integración, Sistema y aceptación. Por el momento no contamos con acceso al código por lo que no podemos definir pruebas unitarias, pero si más adelante es posible las realizaremos.

Tipos: Como no tenemos acceso al código realizaremos exclusivamente pruebas de caja negra hasta que se nos haga entrega del código, principalmente haremos pruebas funcionales, pero si en algún momento se espera un crecimiento en la app, sería indispensable realizar pruebas no funcionales, para asegurar la estabilidad del sistema.

Nivel | Tipo | Técnica | Objetivo
-- | -- | -- | --
Sistema | Funcional | Manual | 1
Sistema | Caja Negra | Manual | 1
Integración | Funcional | Manual | 1
Integración | Caja Negra | Manual | 1
Sistema | Funcional | Manuales |  2
Sistema | Caja Negra | Manuales |  2
Integración | Funcional | Manuales | 2
Integración | Caja Negra | Manuales | 2
Sistema | Funcional | Automatizadas | 3
Sistema | Caja Negra | Automatizadas | 3
Integración | Funcional | Automatizadas | 3
Integración | Caja Negra | Automatizadas | 3
Sistema | Funcional | Automatizadas | 4
Sistema | Caja Negra | Automatizadas | 4
Aceptación| Funcional | Automatizadas  | 3
Aceptación| Caja Negra| Automatizadas  | 3


**2.5 Distribución de Esfuerzo**

Durante la Primera semana nos enfocaremos en la realización de pruebas manuales de reconocimiento , para lo cual contaremos con 2 ingenieros junior los cuales se enfocaran en comprender el funcionamiento de la aplicación y registrar los defectos que vayan surgiendo durante la exploración.

En la **semana 2** se contrataron dos ingenieros adicionales, los cuales se capacitaron en el funcionamiento de la aplicación , para **iniciar el proceso de pruebas manuales**.

En la **semana 3** ya con las pruebas de exploración y con el avance de las pruebas manuales se inicia el proceso de **identificación de casos de automatización**
 
En la **semana 4** ya con los escenario de automatización identificados , se iniciaría el proceso de automatización con una herramienta de **exploración sistemática automatizada** (Ripper) para completar las pruebas de exploración.

En la **semana 5** se desarrollaran los escenarios identificados en las semanas anteriores por medio de las **pruebas E2E** (extremo a extremo) para simular la interacción del usuario con el sistema y así recopilar mas datos sobre posibles errores.

En la **semana 6** se desplegará una nueva versión de Ghost y para identificar posibles impactos con esta nueva versión , se implementaran **pruebas VRT** (Pruebas de regresión visual) las cuales ayudaran al equipo a identificar rápidamente cambios que afecten la ejecución de los escenarios de pruebas.

En la **semana 7** , por motivos de restricciones en el presupuesto , se tuvo que retirar los dos ingenieros adicionados en la semana 2.Por lo que los dos ingenieros iniciales estarán encargados de efectuar las **pruebas e2e complementadas por técnicas de generación de datos** (aleatorias , pseudoaleatorias , apriori)

En la **semana 8** se realizará la **presentación de los resultados obtenidos** y se realizara la **retrospectiva** correspondiente para identificar puntos de retroalimentación y mejora en el proceso de pruebas implementado.

**Diagrama Gantt del Proyecto**

![imagen](https://user-images.githubusercontent.com/111321436/205493609-8d627aab-7d79-4f04-8b07-be8e65400a2d.png)

**Distribución de pruebas**

![imagen](https://user-images.githubusercontent.com/111321436/205493691-cca628b2-63f2-452f-b40c-08137579cdf5.png)

