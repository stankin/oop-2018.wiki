### Разработчики:
* [Киосе Н.](https://crotopus.github.io/lab/), ИДБ-14-12
* [Иванова А.А.](https://aubahoba.github.io/), ИДБ-14-12
* [Аббасова И.И.](https://abbasovai.github.io/), ИДБ-14-12
* [Самсонова М.](http://github.com/MariaSamsonova/OOP_Lab), ИДБ-14-14
* [Гуров Иван](https://gurovivan.github.io/), ИДБ-14-14
* [Нещадин Иван](https://github.com/Exitialis/exitialis.github.io/wiki/Диаграмма-объектов-UML), ИДБ-14-13

### Постановка задачи: Дополнить модель данными для использования диаграммы объектов (ограничить число экземпляров)

### Описание решения
Общее решение состоит в следующих предобразованиях:
* IDEF0 преобразуется в диаграмму классов, см.решение [задачи №1](https://github.com/stankin/oop-2018/wiki/%D0%97%D0%B0%D0%B4%D0%B0%D1%87%D0%B0-%E2%84%961-(Class-Diagram))
* для каждого полученного класса задается число его экземпляров (объектов данного класса)
* полученные экземпляры (объекты) переносятся на диаграмму объектов

### Иллюстрация решения (диаграмма UML)

> Сейчас здесь не тот вид диаграммы!!! Нужна именно ДИАГРАММА КЛАССОВ, а не диаграмма прецедентов

![UML диаграмма](https://crotopus.github.io/lab/images/UML.PNG)
![Диаграмма классов](https://pp.userapi.com/c845124/v845124314/8488/gQhm0Qx9f3Q.jpg)


### Описание контрольных примеров (JSON)

[JSON](https://crotopus.github.io/lab/wiki.json)

```json
{
  "UML": {
    "root": {
      "Array": [
        { 
          "-id": "0" 
        },
        {
          "-id": "1",
          "-parent": "0"
        },
        {
          "-id": "2",
          "-value": "Повар",
          "-vertex": "1",
          "-parent": "1"
        },
        {
          "-id": "3",
          "-value": "Дегустатор",
          "-vertex": "1",
          "-parent": "1"
        },
        {
          "-id": "4",
          "-edge": "1",
          "-parent": "1",
          "-source": "2",
          "-target": "2"
        },
        {
          "-id": "5",
          "-value": "Разрабатывает рецепт",
          "-vertex": "1",
          "-parent": "1"
        },
        {
          "-id": "6",
          "-value": "Пробует блюдо",
          "-vertex": "1",
          "-parent": "1"
        },
        {
          "-id": "10",
          "-edge": "1",
          "-parent": "1",
          "-target": "5"
        },
        {
          "-id": "11",
          "-value": "Готовит блюдо",
          "-vertex": "1",
          "-parent": "1"
        },
        {
          "-id": "12",
          "-edge": "1",
          "-parent": "1",
          "-source": "2",
          "-target": "11"
        },
        {
          "-id": "14",
          "-edge": "1",
          "-parent": "1",
          "-source": "3",
          "-target": "6"
        },
        {
          "-id": "15",
          "-value": "<<extend>>",
          "-edge": "1",
          "-parent": "1",
          "-source": "11",
          "-target": "6"
        },
        {
          "-id": "17",
          "-value": "Смешивает продукты",
          "-vertex": "1",
          "-parent": "1"
        },
        {
          "-id": "18",
          "-value": "<<include>>",
          "-edge": "1",
          "-parent": "1",
          "-source": "11",
          "-target": "17"
        }
      ]
    }
  }
```

### Дополнительные материалы
1. [Диаграммы объектов в PlantUML](http://plantuml.com/object-diagram)
1. [Примеры диаграммы объектов](https://www.uml-diagrams.org/class-diagrams-overview.html)
1. [Классификация диаграмм UML в Википедии](https://ru.wikipedia.org/wiki/UML)
1. [Курс по UML на Интуит](http://www.intuit.ru/studies/courses/1007/229/lecture/5950)
