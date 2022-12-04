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

Las pruebas se llevarán a cabo desde el 3 de diciembre – hasta el 4 de diciembre, para un total de día y medio.
Donde cada ingeniero trabajara un total de 16 horas persona. Un estándar (o promedio) 8 horas por día.

**2.3 Presupuesto de pruebas:**

**2.3.1 Recursos Humanos**

Dos ingenieros junior. Estos ingenieros deben tener un título de pregrado en Ingeniería de sistemas o áreas relacionadas y deben contar con experiencia profesional de entre 0 a 2 años. El salario por cada ingeniero será de 700.000 a 850.000 pesos semanales, de acuerdo a experiencia y habilidades. Esta cotización se soporta en los datos obtenidos en la página talent.com, la cual se basa en más de 50 salarios publicados. Puede visitar la página aquí: [Cotización ](https://co.talent.com/salary?job=automatizador%2Bde%2Bpruebas&%3A~%3Atext=El%20salario%20automatizador%20de%20pruebas%2Cm%C3%A1s%20experimentados%20perciben%20hasta%20%2469.840)(en caso de no abrir la página, intente desde incógnito).

**2.3.2 Recursos Computacionales**

Para las **pruebas manuales** se cuenta con 2 dispositivos con las siguientes características:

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

*2.3.3 Recursos Ecónomicos para la contratación de servicios/personal:**

Para esta estrategia no se cuenta con recursos para contratar personal externo, únicamente se cuenta con el personal de planta (2 ingeniero de pruebas junior).

**2.4 TNT (Técnicas, Niveles y Tipos) de pruebas:**

Técnicas: Ya que se tiene mayor conocimiento del sistema, la pruebas de reconocimiento serán muy pocas realizaremos pruebas manuales, pruebas automatizadas con validación de datos

Nivel: Realizaremos pruebas de Integración, Sistema y aceptación. Por el momento no contamos con acceso al código por lo que no podemos definir pruebas unitarias, pero si más adelante es posible las realizaremos.

Tipos: Como no tenemos acceso al código realizaremos exclusivamente pruebas de caja negra hasta que se nos haga entrega del código, principalmente haremos pruebas funcionales, pero si en algún momento se espera un crecimiento en la app, sería indispensable realizar pruebas no funcionales, para asegurar la estabilidad del sistema.

Nivel | Tipo | Técnica | Objetivo
-- | -- | -- | --
Sistema | Funcional | Manual | 1, 2,   3
Sistema | Caja Negra | Manual | 1, 2,   3
Integración | Funcional | Manual | 1, 2,   3
Integración | Caja Negra | Manual | 1, 2, 3
Sistema | Funcional | Manuales | 1, 2, 3
Sistema | Caja Negra | Manuales | 1, 2, 3
Integración | Funcional | Manuales | 1, 2,   3
Integración | Caja Negra | Manuales | 1, 2, 3
Sistema | Funcional | Automatizadas | 1, 2, 3
Sistema | Caja Negra | Automatizadas | 1, 2, 3
Integración | Funcional | Automatizadas | 1, 2, 3
Integración | Caja Negra | Automatizadas | 1, 2, 3
Sistema | Funcional | Automatizadas | 1, 2,   3
Sistema | Caja Negra | Automatizadas | 1, 2, 3

**2.5 Distribución de Esfuerzo**

En si contamos con el presupuesto de 2 ingenieros junior los cuales trabajaran 16 horas cada uno, por lo tanto, se tiene un total de 32 horas de trabajo del equipo.
Durante ambos días tendremos al equipo QA (2 ingenieros, ingeniero Alpha y Beta) trabajando    en pruebas manuales E2E y pruebas de reconocimiento, en paralelo también ejecutaran pruebas automatizadas, con escenarios ya definidos y diferentes datos aleatorios generados de diferentes maneras.
También se ejecutara un ripper para encontrar posibles errores que no estén dentro de los escenarios de pruebas planteados

**Diagrama Gantt del Proyecto**

![imagen](https://user-images.githubusercontent.com/111321436/205493609-8d627aab-7d79-4f04-8b07-be8e65400a2d.png)

**Distribución de pruebas**

![imagen](https://user-images.githubusercontent.com/111321436/205493691-cca628b2-63f2-452f-b40c-08137579cdf5.png)

