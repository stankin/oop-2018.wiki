### Разработчики:
* [Варварюк А.В.](https://varvariuca.github.io/), ИДБ-14-12
* [Фамилия И.О.](ссылка-на-личную-страницу), ИДБ-14-??
* [Фамилия И.О.](ссылка-на-личную-страницу), ИДБ-14-??
* ...

### Постановка задачи: Преобразовать блоки (activities) F1, F2, F3 к виду диаграммы классов UML (с параметрическими методами)

### Описание решения
Общее решение состоит в следующей ассоциации элементов диаграммы IDEF0 с элементами диаграммы классов:
* стрелки механизмов, относящиеся к персоналу, становятся именами классов
* стрелки механизмов, относящиеся к инструментам, становятся именами атрибутов (свойств) классов
* имена блоков становятся именами операций (методов) классов
* имена входных стрелок и/или стрелок механизмов становятся именами параметров операций (методов)
* имена выходных стрелок становятся именами типов возвращаемых значений операций (методов)

### Иллюстрация решения (диаграмма UML)
![UML диаграмма](https://github.com/VarvariucA/VarvariucA.github.io/blob/master/UML.jpg)

### Описание контрольных примеров (JSON)
<div class="NavFrame">
  <div class="NavHead">
    Заголовок
  </div>
  <div class="NavContent">
     Содержание
  </div>
  <div class="NavPic">
     Изображение
  </div>
</div>
```json
{
  "mxGraphModel": {
    "-dx": "1426",
    "-dy": "720",
    "-grid": "1",
    "-gridSize": "10",
    "-guides": "1",
    "-tooltips": "1",
    "-connect": "1",
    "-arrows": "1",
    "-fold": "1",
    "-page": "1",
    "-pageScale": "1",
    "-pageWidth": "850",
    "-pageHeight": "1100",
    "-background": "#ffffff",
    "-math": "0",
    "-shadow": "0",
    "root": {
      "mxCell": [
        { "-id": "0" },
        {
          "-id": "1",
          "-parent": "0"
        },
        {
          "-id": "33",
          "-value": "Студент",
          "-parent": "1",
          "mxGeometry": {
            "-x": "350",
            "-y": "50",
            "-width": "160",
            "-height": "190",
            "-as": "geometry"
          }
        },
        {
          "-id": "37",
          "-value": "ФИО : String",
          "-vertex": "1",
          "-parent": "33",
          "mxGeometry": {
            "-y": "26",
            "-width": "160",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "34",
          "-value": "НомерЗачётки: Integer",
          "-vertex": "1",
          "-parent": "33",
          "mxGeometry": {
            "-y": "52",
            "-width": "160",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "38",
          "-value": "СреднийБалл:Integer",
          "-vertex": "1",
          "-parent": "33",
          "mxGeometry": {
            "-y": "78",
            "-width": "160",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "39",
          "-value": "Телефон : String",
          "-vertex": "1",
          "-parent": "33",
          "mxGeometry": {
            "-y": "104",
            "-width": "160",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "35",
          "-vertex": "1",
          "-parent": "33",
          "mxGeometry": {
            "-y": "130",
            "-width": "160",
            "-height": "8",
            "-as": "geometry"
          }
        },
        {
          "-id": "36",
          "-value": "Записаться()",
          "-vertex": "1",
          "-parent": "33",
          "mxGeometry": {
            "-y": "138",
            "-width": "160",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "40",
          "-value": "ПолучитьКурс()",
          "-vertex": "1",
          "-parent": "33",
          "mxGeometry": {
            "-y": "164",
            "-width": "160",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "49",
          "-value": "Группа",
          "-vertex": "1",
          "-parent": "1",
          "mxGeometry": {
            "-x": "40",
            "-y": "68",
            "-width": "180",
            "-height": "138",
            "-as": "geometry"
          }
        },
        {
          "-id": "50",
          "-value": "Название: String",
          "-vertex": "1",
          "-parent": "49",
          "mxGeometry": {
            "-y": "26",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "51",
          "-value": "НомерНаправления: Integer",
          "-vertex": "1",
          "-parent": "49",
          "mxGeometry": {
            "-y": "52",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "52",
          "-value": "Староста: String",
          "-vertex": "1",
          "-parent": "49",
          "mxGeometry": {
            "-y": "78",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "54",
          "-vertex": "1",
          "-parent": "49",
          "mxGeometry": {
            "-y": "104",
            "-width": "180",
            "-height": "8",
            "-as": "geometry"
          }
        },
        {
          "-id": "55",
          "-value": "Создать()",
          "-vertex": "1",
          "-parent": "49",
          "mxGeometry": {
            "-y": "112",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "57",
          "-value": "Преподаватель",
          "-vertex": "1",
          "-parent": "1",
          "mxGeometry": {
            "-x": "50",
            "-y": "284",
            "-width": "180",
            "-height": "180",
            "-as": "geometry"
          }
        },
        {
          "-id": "58",
          "-value": "ФИО : String",
          "-vertex": "1",
          "-parent": "57",
          "mxGeometry": {
            "-y": "26",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "59",
          "-value": "Зарплата: Integer",
          "-vertex": "1",
          "-parent": "57",
          "mxGeometry": {
            "-y": "52",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "60",
          "-value": "Адрес: string",
          "-vertex": "1",
          "-parent": "57",
          "mxGeometry": {
            "-y": "78",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "64",
          "-value": "Телефон : String",
          "-vertex": "1",
          "-parent": "57",
          "mxGeometry": {
            "-y": "104",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "61",
          "-vertex": "1",
          "-parent": "57",
          "mxGeometry": {
            "-y": "130",
            "-width": "180",
            "-height": "50",
            "-as": "geometry"
          }
        },
        {
          "-id": "73",
          "-value": "Курс",
          "-vertex": "1",
          "-parent": "1",
          "mxGeometry": {
            "-x": "335",
            "-y": "284",
            "-width": "180",
            "-height": "190",
            "-as": "geometry"
          }
        },
        {
          "-id": "74",
          "-value": "Название: String",
          "-vertex": "1",
          "-parent": "73",
          "mxGeometry": {
            "-y": "26",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "75",
          "-value": "Номер: Integer",
          "-vertex": "1",
          "-parent": "73",
          "mxGeometry": {
            "-y": "52",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "76",
          "-value": "Стоимость: String",
          "-vertex": "1",
          "-parent": "73",
          "mxGeometry": {
            "-y": "78",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "81",
          "-value": "Преподаватель: String",
          "-vertex": "1",
          "-parent": "73",
          "mxGeometry": {
            "-y": "104",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "77",
          "-vertex": "1",
          "-parent": "73",
          "mxGeometry": {
            "-y": "130",
            "-width": "180",
            "-height": "8",
            "-as": "geometry"
          }
        },
        {
          "-id": "78",
          "-value": "ДобавитьСтудента()",
          "-vertex": "1",
          "-parent": "73",
          "mxGeometry": {
            "-y": "138",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "79",
          "-value": "УдалитьСтудента()",
          "-vertex": "1",
          "-parent": "73",
          "mxGeometry": {
            "-y": "164",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "80",
          "-value": "Записан",
          "-edge": "1",
          "-parent": "1",
          "-source": "33",
          "-target": "95",
          "mxGeometry": {
            "-x": "-0.0365",
            "-y": "11",
            "-width": "50",
            "-height": "50",
            "-relative": "1",
            "-as": "geometry",
            "mxPoint": [
              {
                "-x": "232",
                "-y": "68",
                "-as": "sourcePoint"
              },
              {
                "-x": "338",
                "-y": "68",
                "-as": "targetPoint"
              },
              { "-as": "offset" }
            ]
          }
        },
        {
          "-id": "82",
          "-value": "НаходитсяВ",
          "-edge": "1",
          "-parent": "1",
          "-source": "33",
          "-target": "49",
          "mxGeometry": {
            "-x": "0.0713",
            "-y": "-17",
            "-width": "50",
            "-height": "50",
            "-relative": "1",
            "-as": "geometry",
            "mxPoint": [
              {
                "-x": "10",
                "-y": "580",
                "-as": "sourcePoint"
              },
              {
                "-x": "60",
                "-y": "530",
                "-as": "targetPoint"
              },
              { "-as": "offset" }
            ]
          }
        },
        {
          "-id": "95",
          "-value": "Прохождение курса",
          "-vertex": "1",
          "-parent": "1",
          "mxGeometry": {
            "-x": "600",
            "-y": "46",
            "-width": "180",
            "-height": "112",
            "-as": "geometry"
          }
        },
        {
          "-id": "96",
          "-value": "НазваниеКурса : String",
          "-vertex": "1",
          "-parent": "95",
          "mxGeometry": {
            "-y": "26",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "99",
          "-value": "Оценка: Integer",
          "-vertex": "1",
          "-parent": "95",
          "mxGeometry": {
            "-y": "52",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "97",
          "-vertex": "1",
          "-parent": "95",
          "mxGeometry": {
            "-y": "78",
            "-width": "180",
            "-height": "8",
            "-as": "geometry"
          }
        },
        {
          "-id": "98",
          "-value": "ПолучитьБалл()",
          "-vertex": "1",
          "-parent": "95",
          "mxGeometry": {
            "-y": "86",
            "-width": "180",
            "-height": "26",
            "-as": "geometry"
          }
        },
        {
          "-id": "100",
          "-value": "Проходит",
          "-edge": "1",
          "-parent": "1",
          "-source": "98",
          "-target": "73",
          "mxGeometry": {
            "-x": "-0.1232",
            "-y": "30",
            "-width": "50",
            "-height": "50",
            "-relative": "1",
            "-as": "geometry",
            "mxPoint": [
              {
                "-x": "540",
                "-y": "140",
                "-as": "sourcePoint"
              },
              {
                "-x": "590",
                "-y": "90",
                "-as": "targetPoint"
              },
              { "-as": "offset" }
            ]
          }
        },
        {
          "-id": "101",
          "-value": "Преподаёт",
          "-edge": "1",
          "-parent": "1",
          "-source": "57",
          "-target": "73",
          "mxGeometry": {
            "-x": "-0.0246",
            "-y": "16",
            "-width": "50",
            "-height": "50",
            "-relative": "1",
            "-as": "geometry",
            "mxPoint": [
              {
                "-x": "420",
                "-y": "430",
                "-as": "sourcePoint"
              },
              {
                "-x": "470",
                "-y": "380",
                "-as": "targetPoint"
              },
              { "-as": "offset" }
            ]
          }
        }
      ]
    }
  }
}
```

### Дополнительные материалы
1. [Диаграммы классов в PlantUML](http://plantuml.com/class-diagram)
1. [Примеры диаграммы классов](https://www.uml-diagrams.org/class-diagrams-overview.html)
1. [Классификация диаграмм UML в Википедии](https://ru.wikipedia.org/wiki/UML)
1. [Курс по UML на Интуит](http://www.intuit.ru/studies/courses/1007/229/lecture/5950)
