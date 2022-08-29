# Templates

Нужны:

* Списки
* Нумерованные списки
    * Многоуровневые списки
* Покраска текста
* Таблицы
    * Перенос текста в ячейках
* Картинки
* Подсветка кода
* Комментарии
* TOC
 


RED COLOR = #EC5F5F, ${\color{#EC5F5F}example}$

YELLOW COLOR = #E8A053, $\color{#E8A053}{example}$

PINK COLOR = #E853D9,  $\color{#E853D9}{example}$

|            | Nominativ | Akkusativ | Dativ | Genitiv |
|---         |---        |---        |---    |---      |
| Maskulinum <br /> + Neutrum |          |          |        |       |
| Neutrum    |           |           |       |         |
| Femininum  |           |           |       |         |
| Plural     |           |           |       |         |

| Nomen | Verb | Nomen | Verb |
|---    |---   |---    |---   |
| ich   | gehe | wir   | gehen |
| du    | gehest | ihr | gehet |
| er, es, sie, man| geht | sie, Sie | gehen |

WITHOUT COLORING: MULTIROWS
<table>
  <tr>
    <th>Project</th>
    <th>Environment</th>
    <th>Data1</th>
    <th>Multiple Data 1 </th>
    <th>Multiple Data 2 </th>
  </tr>
  <tr>
    <td rowspan="3">project1</td>
    <td rowspan="3">prod</td>
    <td rowspan="3">project1data</td>
    <td>project1 </td><td>multi row data1</td>
  </tr>
  <tr>
    <td>project1 </td><td>multi row data2</td>
  </tr>
  <tr>
    <td>project1 </td><td>multi row data3</td>
  </tr>
</table>
