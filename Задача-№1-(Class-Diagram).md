### Разработчики:
* [Варварюк А.В.](https://varvariuca.github.io/), ИДБ-14-12
* [Номерова А.В.](https://annie-kelyas.github.io/), ИДБ-14-12
* [Игнатьев М.Ю.](https://ignatevm.github.io/), ИДБ-14-12
* [Матвеев А.С.](https://keklgar.github.io/), ИДБ-14-13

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
![UML диаграмма](https://github.com/VarvariucA/VarvariucA.github.io/blob/master/uml.jpg)

### Описание контрольных примеров (JSON)
<details>
<summary>JS-код. Варварюк. Построение и проверка построения прямоугольника. </summary>

```
<!DOCTYPE html5>
<html>
	<head>
		<script>
			var x3,y3;
			//Функция проверки
			var u = function unit_test(xu,yu)
			{
				if (x3==xu && y3==yu) 
				{
					alert('Тест пройден');
				}
				else 
				{
					alert('Тест не пройден');
				}
			}
			//Функция рисования
			var d = function draw() 
			{
				var c = canvas.getContext('2d').clearRect(0, 0, canvas.width, canvas.height);
				var s = document.getElementById('text1').value.split(",");
				var x1 = parseInt(s[0]);
				var y1 = parseInt(s[1]);
				var x2 = parseInt(s[2]);
				var y2 = parseInt(s[3]);
				c = document.getElementById('canvas').getContext('2d').strokeRect(x1,y1,x2,y2);
				x3=x1+x2; y3=y1+y2;
				return[x3,y3];
			}
		</script>
	</head>
	<body>
		<input type="text" id="text1" value="10,20,160,160"> 
		<input type="button" onclick="d()" value="Построить"/>
		<input type="button" onclick="u(170,180)" value="Проверить"/>
	<br>
	<canvas id="canvas" width="800" height="800">
	</body>
	</html>	
```
</details>


<details>
<summary>JSON-код </summary>

```
JSON-код для прямоугольников с текстом
"rectangle":
   [{"X1":"10", "Y1":"20", "W":"160", "H":"50", "Tx":"P1_1"},
    {"X1":"10", "Y1":"70", "W":"160", "H":"50", "Tx":""},
    {"UL":"10", "UR":"120", "DL":"160", "DL":"50", "Tx":"F1(C1, F3_O1) = F1_O"}
]
}

```
</details>




### Дополнительные материалы
1. [Диаграммы классов в PlantUML](http://plantuml.com/class-diagram)
1. [Примеры диаграммы классов](https://www.uml-diagrams.org/class-diagrams-overview.html)
1. [Классификация диаграмм UML в Википедии](https://ru.wikipedia.org/wiki/UML)
1. [Курс по UML на Интуит](http://www.intuit.ru/studies/courses/1007/229/lecture/5950)
