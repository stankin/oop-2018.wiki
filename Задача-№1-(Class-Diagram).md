### Разработчики:
* [Варварюк А.В.](https://varvariuca.github.io/), ИДБ-14-12
* [Номерова А.В.](https://annie-kelyas.github.io/), ИДБ-14-12
* [Игнатьев М.Ю.](https://ignatevm.github.io/), ИДБ-14-12

### Постановка задачи: Преобразовать блоки (activities) F1, F2, F3 к виду диаграммы классов UML (с параметрическими методами)

### Описание решения
Общее решение состоит в следующей ассоциации элементов диаграммы IDEF0 с элементами диаграммы классов:
* стрелки механизмов, относящиеся к персоналу, становятся именами классов
* стрелки механизмов, относящиеся к инструментам, становятся именами атрибутов (свойств) классов
* имена блоков становятся именами операций (методов) классов
* имена входных стрелок и/или стрелок механизмов становятся именами параметров операций (методов)
* имена выходных стрелок становятся именами типов возвращаемых значений операций (методов)

### Иллюстрация решения (диаграмма UML)
![](https://github.com/VarvariucA/VarvariucA.github.io/blob/master/UML%20N2.jpg)
![UML диаграмма](https://github.com/VarvariucA/VarvariucA.github.io/blob/master/UML.jpg)

### Описание контрольных примеров (JSON)
<details>
  <summary>JSON-код </summary>
JSON-код для прямоугольников с текстом<br>
"rectangle":<br>
   [{"UL":"10", "UR":"210", "DL":"60", "DL":"210", "Tx":"P1_1"}, <br>
    {"UL":"60", "UR":"210", "DL":"110", "DL":"210", "Tx":""},<br>
    {"UL":"110", "UR":"210", "DL":"160", "DL":"210", "Tx":"F1(C1, F3_O1) = F1_O"}<br>
]<br>
}<br>
</details>

<details>
<summary>JS-код </summary>
var c=document.getElementById("myCanvas");<br>
var ctx=c.getContext("2d");<br>
ctx.rect(20,20,150,100);<br>
ctx.stroke();<br>
</details>
<br>



### Дополнительные материалы
1. [Диаграммы классов в PlantUML](http://plantuml.com/class-diagram)
1. [Примеры диаграммы классов](https://www.uml-diagrams.org/class-diagrams-overview.html)
1. [Классификация диаграмм UML в Википедии](https://ru.wikipedia.org/wiki/UML)
1. [Курс по UML на Интуит](http://www.intuit.ru/studies/courses/1007/229/lecture/5950)
