## Semana 2
<table>
  <tr>
    <th>Fecha</th>
    <th>Actividad</th>
  </tr>
  <tr>
    <td rowspan="2">11_Febrero</td>
    <td>Creación del repositorio</td>
  </tr>
  <tr>
    <td>Se definen las aplicaciones con las que se trabajaran en el transcurso del proyecto</td>
  </tr>
  <tr>
    <td rowspan="5">18_Agosto</td>
    <td>Base inicial de la estrategia de pruebas</td>
  </tr>
  <tr>
    <td>Descripción técnica sobre la aplicación móvil K-9 Mail</td>
  </tr>
  <tr>
    <td>Descripción técnica sobre la aplicación móvil Chiper</td>
  </tr>
  <tr>
    <td>Pruebas exploratorias de la aplicación móvil K-9 Mail</td>
  </tr>
  <tr>
    <td>Pruebas exploratorias de la aplicación móvil Chiper</td>
  </tr>
</table>

## Semana 3
<table>
  <tr>
    <th>Fecha</th>
    <th>Actividad</th>
  </tr>
  <tr>
    <td>19_Agosto</td>
    <td rowspan="2">Capacitación de cada recurso, tema: E2E. Se decidió utilizar Cypress como herramienta sobre la cuál se trabajará E2E debido a su performance en ejecución, no utiliza Selenium, es un proyecto robusto y escrito en javascript, perfecto para la web.</td>
  </tr>
  <tr>
    <td>20_Agosto</td>
  </tr>
  <tr>
    <td>22_Agosto</td>
    <td>
        Base inicial de la implementación de E2E. Se decide hacer un paquete en NPM, y que se trabaje con consola. Para 
        eso se define los siguiente:
       [[images/texto.PNG]]
    </td>
  </tr>
  <tr>
    <td>23_Agosto</td>
    <td>
       Se crea presentación con el reporte de los avances del proyecto. En el siguiente link se podra ver la presentacion 
       realizada https://www.youtube.com/watch?v=gFlefBM10NM&feature=youtu.be
    </td>
  </tr>
  <tr>
    <td rowspan="2">24_Agosto</td>
    <td>
       A partir de la capacitación sobre las pruebas E2E se diseña diagrama explicando el ciclo de vida de esta prueba con 
       el fin de entenderla y así inicial la implementacion en la aplicación
       [[images/ArquitesturaE2E.PNG]]
     </td>
  </tr>
  <tr>
    <td>
       Con base al plan realizado para la implementacion de las pruebas E2E se realiza el siguiente avance sobre la 
       aplicacion
       Como se puede apreciar se esta ejecutando el comando jjss con la informacion necesaria para la prueba, como es solo 
       la parte inicial aun no se tiene la parametrizacion necesaria para ejecutar un proyecto en especifico por lo que 
       las pruebas las realiza de acuerdo a los casos de pruebas existentes en la carpeta integration
       [[images/Avance1.PNG]]
       Para e caso de mostrar el avance el proyecto se ejecutan dos pruebas donde se puede evidenciar el resultado 
       generado
       [[images/avance2.PNG]]
     </td>
  </tr>
</table>

## Semana 4
<table>
  <tr>
    <th>Fecha</th>
    <th>Actividad</th>
  </tr>
  <tr>
    <td>28_Agosto</td>
    <td rowspan="2">Capacitación de cada recurso, tema: Lighthouse y Headless Testing. Con el estudio de este tema nos permite tener una visual diferente en la ejecucion de las pruebas con el fin de disminuir los recursos del sistema al usar algun framework de pruebas E2E para el desarrollo de nuestra aplicacion</td>
  </tr>
  <tr>
    <td>29_Agosto</td>
  </tr>
  <tr>
    <td rowspan="2">31_Agosto</td>
    <td>Teniendo en cuenta los temas vistos en la capacitacion se propone colocar las siguientes funcionalidades dentro de la aplicacion:
        <ul>
            <li type= disc>Se genera un menu en el cual el usuario tiene la posibilidad de selecionar dos opciones</li>
            <ul>
                <li>Headed end to end tests, el cual permite ejecutar las pruebas haciendo uso del navegador. </li>
                <li>Headless end to end tests, permite realizar las pruebas sin hacer uso del navegador</li>
            </ul>
            <li type= disc>Para el caso de las pruebas Headed end to end tests se tendra la posibilidad de seleccionar el navegador en el cual se quieren realizar las pruebas</li>
            <li type= disc>Finalizada la ejecucion de las pruebas se generara el reporte correspondiente a la prueba realizada</li>
<li type= disc>Para el caso de las pruebas Headless end to end tests a parte del reporte que se genera por la terminal se crea un video en el cual se puede visualizar todo el proceso de pruebas realizados facilitando al usuario que utilice la aplicacion tener mas clara la posible causa de los errores cuando se presenten</li>
        </ul>
</td>
  </tr>
  <tr>
    <td>Se genera el reporte explicando de manera un poco mas detallada los temas relacionados a la aplicación junto con los temas solicitados para este primer sprint</td>
  </tr>
</table>