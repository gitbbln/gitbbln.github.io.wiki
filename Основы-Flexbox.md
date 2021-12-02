
Автор оригинала: css-tricks.com
![](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

<details>
  <summary><b>Background</b></summary>
  <!-- have to be followed by an empty line! -->
Модуль Flexbox Layout (Flexible Box) ([W3C Candidate
Recommendation](https://www.w3.org/TR/css-flexbox/) от октября 2017 г.)
направлен на обеспечение более эффективного способа размещения,
выравнивания и распределения пространства между элементами в контейнере,
даже если их размер неизвестен и / или динамичен (Flex значит
«гибкий»).
</details>
Основная идея flex layout состоит в том, чтобы дать контейнеру
возможность изменять ширину / высоту его элементов (и порядок), чтобы
наилучшим образом заполнить доступное пространство (главным образом, для
отображения на всех типах устройств с любым размером экрана). Flex
контейнер расширяет элементы, чтобы заполнить доступное свободное
пространство, или сжимает их, чтобы предотвратить переполнение.

Наиболее важно то, что макет flexbox не зависит от направления, в
отличие от обычных макетов (block на вертикальной основе и inline на
горизонтальной основе). Хотя они хорошо работают для страниц, им не
хватает гибкости (без каламбура :-)) для поддержки больших или сложных
приложений (особенно когда речь идет об изменении ориентации, изменении
размера, растяжении, сжатии и т.д.).

**Примечание**: Flexbox layout наиболее подходит для компонентов
приложения и мелкомасштабных макетов, а Grid layout предназначен для
макетов большего масштаба.


<details>
  <summary><b>Основы и терминология</b></summary>
  <!-- have to be followed by an empty line! -->

Поскольку flexbox --- это целый модуль, а не одно свойство, он включает
в себя множество элементов с набором свойств. Некоторые из них
предназначены для установки в контейнере (родительский элемент принято
называть «flex контейнер»), в то время как другие предназначены для
установки в дочерних элементах (так называемые «flex элементы»).

Если «обычная» компоновка основана как на блочном, так и на inline
направлениях, flex layout основана на «направлениях flex-flow».
Пожалуйста, посмотрите на этот рисунок из спецификации, объясняющий
основную идею гибкого макета.

![](https://css-tricks.com/wp-content/uploads/2018/11/00-basic-terminology.svg)

Элементы будут расположены либо в направлении главной оси (**main axis**
от **main-start** до **main-end**) или в направлении поперечной оси
(**cross axis** от **cross-start** до **cross-end**).


-   **main axis** --- главная ось flex контейнера --- это основная ось,
    вдоль которой располагаются flex элементы. Будьте внимательны, эта
    ось не обязательна горизонтальная; это зависит от **flex-direction**
    свойства (см. ниже).
-   **main-start | main-end** --- flex элементы помещаются в контейнер,
    начиная с main-start и заканчивая main-end.
-   **main size** --- ширина или высота flex элемента, в зависимости от
    того, что находится в основном измерении. Определяется основным
    размером flex элементов т.е. свойством 'width' или 'height', в
    зависимости от того, что находится в основном измерении.
-   **cross axis** --- ось перпендикулярная главной оси, называется
    поперечной осью. Её направление зависит от направления главной оси.
-   **cross-start | cross-end** --- flex строки заполняются элементами
    и помещаются в контейнер, начиная от cross-start flex контейнера по
    направлению к cross-end.
-   **cross size** --- ширина или высота flex элемента. В зависимости от
    css свойства flex-direction, это ширина или высота элемента. Это
    всегда поперечный размер flex элементов.
</details>

Свойства для Родителя (flex контейнер)
--------------------------------------

![](https://css-tricks.com/wp-content/uploads/2018/10/01-container.svg)


#### display


Определяет flex контейнер; inline или block в зависимости от заданного
значения. Включает flex контекст для всех потомков первого уровня.


    .container {
      display: flex; /* or inline-flex */
    }


Имейте в виду:

Обратите внимание, что CSS-столбцы columns не влияют на flex контейнер.


#### flex-direction


![](https://css-tricks.com/wp-content/uploads/2018/10/flex-direction.svg)
Устанавливает основную ось, таки
м образом определяя направление flex
элементов, помещаемых в flex контейнер. Flexbox --- это (помимо
дополнительной упаковки) концепция однонаправленного макета. Думайте о
flex элементах, как о первичных раскладках в горизонтальных рядах или
вертикальных столбцах.


    .container {
      flex-direction: row | row-reverse | column | column-reverse;
    }



-   **row** (по умолчанию): слева направо в **ltr**; справа налево в
    **rtl**
-   **row-reverse** справа налево **ltr**; слева направо в **rtl**
-   **column**: так же, как и **row** но сверху вниз
-   **column-reverse**: то же самое, **row-reverse** но снизу вверх



#### flex-wrap


![](https://css-tricks.com/wp-content/uploads/2018/10/flex-wrap.svg)
По умолчанию гибкие элементы будут пытаться уместиться на одной строке.
Вы можете изменить это и позволить элементам переходить на новую строку
по мере необходимости с помощью этого свойства.


    .container{
      flex-wrap: nowrap | wrap | wrap-reverse;
    }



-   **nowrap** (по умолчанию): все flex элементы будут в одной строке
-   **wrap**: flex-элементы будут перенесены на несколько строк сверху
    вниз.
-   **wrap-reverse**: flex-элементы будут перенесены на несколько строк
    снизу вверх.


Посмотреть визуальные демоверсии поведения flex-wrap можно
[здесь](https://css-tricks.com/almanac/properties/f/flex-wrap/).


#### flex-flow (Применяется к: родительскому элементу flex-контейнера)


Это сокращение для **flex-direction** и **flex-wrap** свойств, которые
вместе определяют основные и поперечные оси flex контейнера. Значением
по умолчанию является **row nowrap**.


    flex-flow: <‘flex-direction’> || <‘flex-wrap’>



#### justify-content

![](https://css-tricks.com/wp-content/uploads/2018/10/justify-content.svg)

Это свойство определяет выравнивание вдоль главной оси. Оно помогает
распределить дополнительный остаток свободного пространства, когда-либо
все flex элементы в строке негибкие, либо гибкие, но достигли своего
максимального размера. Это также обеспечивает некоторый контроль над
выравниванием элементов, когда они переполняют линию.


    .container {
      justify-content: flex-start | flex-end | center | space-between | space-around | space-evenly | start | end | left | right ... + safe | unsafe;
    }



-   **flex-start** (по умолчанию): элементы сдвинуты в начало
    flex-direction направления.
-   **flex-end**: элементы сдвинуты ближе к концу flex направления.
-   **start**: элементы сдвинуты к началу **writing-mode** направления.
-   **end**: элементы сдвинуты в конце **writing-mode** направления.
-   **left**: элементы сдвинуты по направлению к левому краю контейнера,
    если это не имеет смысла **flex-direction**, тогда он ведет себя как
    **start**.
-   **right**: элементы сдвинуты по направлению к правому краю
    контейнера, если это не имеет смысла **flex-direction**, тогда он
    ведет себя как **start**.
-   **center**: элементы центрированы вдоль линии
-   **space-between**: элементы равномерно распределены по линии; первый
    элемент находится в начале строки, последний элемент в конце строки
-   **space-around**: элементы равномерно распределены по линии с
    одинаковым пространством вокруг них. Обратите внимание, что
    визуально пространства не равны, так как все элементы имеют
    одинаковое пространство с обеих сторон. Первый элемент будет иметь
    одну единицу пространства напротив края контейнера, но две единицы
    пространства между следующим элементом, потому что у следующего
    элемента есть свой собственный интервал, который применяется.
-   **space-evenly**: элементы распределяются таким образом, чтобы
    расстояние между любыми двумя элементами (и расстояние до краев)
    было одинаковым.


Обратите внимание, что поддержка браузером этих значений имеет свои
нюансы. Например, **space-between** никогда не получал поддержку Edge, а
start / end / left / right еще нет в Chrome. В MDN [есть подробные
графики](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content).
Самые безопасные значения это **flex-start**, **flex-end** и
**center**.

Есть также два дополнительных ключевых слова, которые вы можете связать
с этими значениями: **safe** и **unsafe**. Использование **safe**
гарантирует, что как бы вы ни занимались этим типом позиционирования, вы
не сможете расположить элемент таким образом, чтобы он отображался за
пределами экрана (например, сверху) так, чтобы содержимое тоже не могло
быть прокручено (это называется «потеря данных»).


#### align-items


![](https://css-tricks.com/wp-content/uploads/2018/10/align-items.svg))

Это свойство определяет поведение по умолчанию того, как flex элементы
располагаются вдоль поперечной оси на текущей линии. Думайте об этом как
о justify-content версии для поперечной оси (перпендикулярной главной
оси).


    .container {
      align-items: stretch | flex-start | flex-end | center | baseline | first baseline | last baseline | start | end | self-start | self-end + ... safe | unsafe;
    }


-   **stretch** (по умолчанию): растягивать, чтобы заполнить контейнер
    (все еще соблюдаются min-width / max-width)
-   **flex-start** / **start** / **self-start**: элементы размещаются в
    начале поперечной оси. Разница между ними невелика и заключается в
    соблюдении **flex-direction** правил или **writing-mode** правил.
-   **flex-end** / **end** / **self-end**: элементы располагаются в
    конце поперечной оси. Разница опять-таки тонкая и заключается в
    соблюдении **flex-direction** или **writing-mode** правил.
-   **center**: элементы центрированы по поперечной оси
-   **baseline**: элементы выровнены, по их базовой линии


**safe** и **unsafe** ключевые слова модификаторов могут быть
использованы в сочетании со всеми из этих ключевых слов ([хотя это
поддерживается не всеми
браузерами](https://developer.mozilla.org/en-US/docs/Web/CSS/align-items)),
это помогает предотвратить выравнивание элементов таким образом, что
содержание становится недоступным.


#### align-content


![](https://css-tricks.com/wp-content/uploads/2018/10/align-content.svg)
Это свойство выравнивает линии в пределах flex контейнера, когда есть
дополнительное пространство на поперечной оси, подобно тому, как
**justify-content** выравнивает отдельные элементы в пределах главной
оси.

**Примечание**: это свойство не действует, когда есть только одна строка
flex элементов.


    .container {
      align-content: flex-start | flex-end | center | space-between | space-around | space-evenly | stretch | start | end | baseline | first baseline | last baseline + ... safe | unsafe;
    }



-   **flex-start** / **start**: элементы, сдвинуты в начало контейнера.
    Более поддерживаемый **flex-start** использует, **flex-direction** в
    то время как **start** использует **writing-mode** направление.
-   **flex-end** / **end**: элементы, сдвинуты в конец контейнера. Более
    поддерживаемый **flex-end** использует **flex-direction** в то время
    как **end** использует **writing-mode** направление.
-   **center**: элементы выровнены по центру в контейнере
-   **space-between**: элементы равномерно распределены; первая строка
    находится в начале контейнера, а последняя --- в конце
-   **space-around**: элементы равномерно распределены с равным
    пространством вокруг каждой строки
-   **space-evenly**: элементы распределены равномерно, вокруг них
    одинаковое пространство
-   **stretch** (по умолчанию): линии растягиваются, чтобы занять
    оставшееся пространство


**safe** и **unsafe** ключевые слова модификаторов могут быть
использованы в сочетании со всеми из этих ключевых слов (хотя это
поддерживается не всеми браузерами), это помогает предотвратить
выравнивание элементов таким образом, что содержание становится
недоступным.


Свойства для первых дочерних элементов(flex элементы)
-----------------------------------------------------

![](https://css-tricks.com/wp-content/uploads/2018/10/02-items.svg)

#### order

![](https://css-tricks.com/wp-content/uploads/2018/10/order.svg)
По умолчанию flex элементы располагаются в исходном порядке. Однако
свойство **order** управляет порядком их появления в контейнере flex.

    .item {
      order: <integer>; /* default is 0 */
    }



#### flex-grow


![](https://css-tricks.com/wp-content/uploads/2018/10/order.svg)

Это свойство определяет способность flex элемента растягиваться в случае
необходимости. Оно принимает значение от нуля, которое служит
пропорцией. Это свойство, какое количество доступного пространства
внутри гибкого контейнера должен занимать элемент.

Если для всех элементов **flex-grow** установлено значение 1, оставшееся
пространство в контейнере будет равномерно распределено между всеми
дочерними элементами. Если один из дочерних элементов имеет значение 2,
этот элемент займет в два раза больше места, чем остальные (или
попытается, по крайней мере).


    .item {
      flex-grow: <number>; /* default 0 */
    }


Отрицательные числа не поддерживаются.


#### flex-shrink


Это свойство определяет способность гибкого элемента сжиматься при
необходимости.


    .item {
      flex-shrink: <number>; /* default 1 */
    }


Отрицательные числа не поддерживаются.

#### flex-basis

Это свойство определяет размер элемента по умолчанию перед
распределением оставшегося пространства. Это может быть длина (например,
20%, 5rem и т.д.) Или ключевое слово. Ключевое слово **auto** означает
«смотри на мое width или height свойство». Ключевое слово **content**
означает «размер на основе содержимого элемента» --- это ключевое слово
все еще не очень хорошо поддерживается, так что трудно проверить что для
него используется **max-content**, **min-content** или **fit-content**.


    .item {
      flex-basis: <length> | auto; /* default auto */
    }

Если установлено значение **0**, дополнительное пространство вокруг
содержимого не учитывается. Если установлено значение **auto**,
дополнительное пространство распределяется в зависимости от его
**flex-grow** значения.

<details>
  <summary><span style="color:#0000FF">Смотрите этот рисунок</</span></summary>
  <!-- have to be followed by an empty line! -->

![](https://www.w3.org/TR/css-flexbox-1/images/rel-vs-abs-flex.svg)

</details>

#### flex


Это сокращение для использования **flex-grow**, **flex-shrink** и
**flex-basis** вместе. Второй и третий параметры (**flex-shrink** и
**flex-basis**) являются необязательными. По умолчанию это **0** **1**
**auto**.


    .item {
      flex: none | [ <'flex-grow'> <'flex-shrink'>? || <'flex-basis'> ]
    }


**Рекомендуется использовать это сокращенное свойство**, а не
устанавливать отдельные свойства. Это сокращение разумно устанавливает
другие значения.


#### align-self

![](https://css-tricks.com/wp-content/uploads/2018/10/align-self.svg)
Это свойство позволяет переопределить выравнивание по умолчанию (или
указанное с помощью **align-items**) для отдельных элементов flex.
Пожалуйста, смотрите **align-items** свойство, чтобы понять доступные
значения.


    .item {
      align-self: auto | flex-start | flex-end | center | baseline | stretch;
    }


Обратите внимание что свойства **float**, **clear** и **vertical-align**
не влияют на flex элементы.


Примеры
-------


Давайте начнем с очень простого примера, решающего почти ежедневную
проблему: идеальное центрирование. Самое простое решение для этой задачи
--- это использовать flexbox.


    .parent {
      display: flex;
      height: 300px; /* Или что угодно */
    }

    .child {
      width: 100px;  /* Или что угодно */
      height: 100px; /* Или что угодно */
      margin: auto;  /* Магия! */
    }

Так происходит благодаря тому, что свойство вертикального выравнивания
margin установленное в **auto** во flex контейнере, поглощает
дополнительное пространство. Таким образом, установка margin в **auto**
сделает объект идеально отцентрированным по обеим осям.

Теперь давайте используем еще несколько свойств. Рассмотрим список из 6
элементов, все с фиксированными размерами, но могут быть и авторазмеры.
Мы хотим, чтобы они были равномерно распределены по горизонтальной оси,
чтобы при изменении размера браузера все масштабировалось хорошо и без
медиа запросов.


    .flex-container {
      /* Сначала мы создаем flex контекст */
      display: flex;
      
      /* Затем мы определяем flex-direction и разрешаем элементам переходить на новые строки
       * Запомните, что это то же самое что и:
       * flex-direction: row;
       * flex-wrap: wrap;
       */
      flex-flow: row wrap;
      
      /* Затем мы определяем, как распределяется оставшееся пространство */
      justify-content: space-around;
    }

Готово. Все остальное --- это просто стайлинг.
<span>See the Pen <a href="https://codepen.io/team/css-tricks/pen/EKEYob">
  Demo Flexbox 1</a> by CSS-Tricks (<a href="https://codepen.io/team/css-tricks">@css-tricks</a>)
  on <a href="https://codepen.io">CodePen</a>.</span>

   
  
  
<style>
.flex-container {
  /* We first create a flex layout context */
  display: flex;
  
  /* Then we define the flow direction 
     and if we allow the items to wrap 
   * Remember this is the same as:
   * flex-direction: row;
   * flex-wrap: wrap;
   */
  flex-flow: row wrap;
  
  /* Then we define how is distributed the remaining space */
  justify-content: space-around;
  
  padding: 0;
  margin: 0;
  list-style: none;
}

.flex-item {
  background: tomato;
  padding: 5px;
  width: 200px;
  height: 150px;
  margin-top: 10px;
  line-height: 150px;
  color: white;
  font-weight: bold;
  font-size: 3em;
  text-align: center;
}
</style>

  <script>
  window.console = window.console || function(t) {};
</script>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/prefixfree/1.0.7/prefixfree.min.js"></script>

  
  <script>
  if (document.location.search.match(/type=embed/gi)) {
    window.parent.postMessage("resize", "*");
  }
</script>

<body translate="no" >
  <ul class="flex-container">
  <li class="flex-item">1</li>
  <li class="flex-item">2</li>
  <li class="flex-item">3</li>
  <li class="flex-item">4</li>
  <li class="flex-item">5</li>
  <li class="flex-item">6</li>
</ul>
  
  <script src='https://cdnjs.cloudflare.com/ajax/libs/jquery/2.1.3/jquery.min.js'></script>
<script src='https://cdnjs.cloudflare.com/ajax/libs/modernizr/2.8.3/modernizr.min.js'></script>
  
  

</body>

</html>
 

Давайте попробуем что-нибудь еще. Представьте, что у нас есть
выровненные по правому краю элементы навигации в верхней части нашего
веб-сайта, но мы хотим, чтобы они были выровнены по ширине на экранах
среднего размера и располагались в один столбец на небольших
устройствах. Это достаточно просто.


    /* Большие экраны */
    .navigation {
      display: flex;
      flex-flow: row wrap;
      /* Это выровняет элементы по конечной части линии на главной оси */
      justify-content: flex-end;
    }

    /* Средние экраны */
    @media all and (max-width: 800px) {
      .navigation {
        /* На экранах среднего размера мы центрируем элементы, равномерно распределяя пустое пространство вокруг элементов */
        justify-content: space-around;
      }
    }

    /* Маленькие экраны */
    @media all and (max-width: 500px) {
      .navigation {
        /* На маленьких экранах мы больше не используем направление строки, а используем столбец */
        flex-direction: column;
      }
    }



  <span>See the Pen <a href="https://codepen.io/team/css-tricks/pen/YqaKYR">
  Demo Flexbox 2</a> by CSS-Tricks (<a href="https://codepen.io/team/css-tricks">@css-tricks</a>)
  on <a href="https://codepen.io">CodePen</a>.</span>


<!DOCTYPE html>
<html lang="en" >

<head>

  <meta charset="UTF-8">
  
<link rel="apple-touch-icon" type="image/png" href="https://cpwebassets.codepen.io/assets/favicon/apple-touch-icon-5ae1a0698dcc2402e9712f7d01ed509a57814f994c660df9f7a952f3060705ee.png" />
<meta name="apple-mobile-web-app-title" content="CodePen">

<link rel="shortcut icon" type="image/x-icon" href="https://cpwebassets.codepen.io/assets/favicon/favicon-aec34940fbc1a6e787974dcd360f2c6b63348d4b1f4e06c77743096d55480f33.ico" />

<link rel="mask-icon" type="image/x-icon" href="https://cpwebassets.codepen.io/assets/favicon/logo-pin-8f3771b1072e3c38bd662872f6b673a722f4b3ca2421637d5596661b4e2132cc.svg" color="#111" />


  <title>CodePen - Demo Flexbox 2</title>
  

  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/normalize/5.0.0/normalize.min.css">

  
  
<style>
.navigation {
  display: flex;
  flex-flow: row wrap;
  justify-content: flex-end;
  
  list-style: none;
  margin: 0; 
  background: deepskyblue;
}

.navigation a {
  text-decoration: none;
  display: block;
  padding: 1em;
  color: white;
}

.navigation a:hover {
  background: #1565C0;
}

@media all and (max-width: 800px) {
  .navigation {
    justify-content: space-around;
  }
}

@media all and (max-width: 600px) {
  .navigation {
    flex-flow: column wrap;
    padding: 0;
  }
  .navigation a { 
    text-align: center; 
    padding: 10px;
    border-top: 1px solid rgba(255, 255, 255,0.3); 
    border-bottom: 1px solid rgba(0, 0, 0, 0.1); 
  }
  .navigation li:last-of-type a {
    border-bottom: none;
  }
}
</style>

  <script>
  window.console = window.console || function(t) {};
</script>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/prefixfree/1.0.7/prefixfree.min.js"></script>

  
  <script>
  if (document.location.search.match(/type=embed/gi)) {
    window.parent.postMessage("resize", "*");
  }
</script>


</head>

<body translate="no" >
  <ul class="navigation">
  <li><a href="#">Home</a></li>
  <li><a href="#">About</a></li>
  <li><a href="#">Products</a></li>
  <li><a href="#">Contact</a></li>
</ul>
  
  <script src='https://cdnjs.cloudflare.com/ajax/libs/jquery/2.1.3/jquery.min.js'></script>
<script src='https://cdnjs.cloudflare.com/ajax/libs/modernizr/2.8.3/modernizr.min.js'></script>
  
  

</body>

</html>

Давайте попробуем что-то еще лучше, играя с гибкостью flex элементов!
Как насчет 3-колоночного макета в полную высоту страницы с хедором и
футером. И не зависит от исходного порядка элементов.


    .wrapper {
      display: flex;
      flex-flow: row wrap;
    }

    /* Мы говорим, что все элементы имеют ширину 100%, через flex-base */
    .wrapper > * {
      flex: 1 100%;
    }

    /* Мы используем исходный порядок для первого мобильно варианта
     * 1. header
     * 2. article
     * 3. aside 1
     * 4. aside 2
     * 5. footer
     */

    /* Средние экраны */
    @media all and (min-width: 600px) {
      /* Мы говорим обеим боковым панелям встать в одну строку */
      .aside { flex: 1 auto; }
    }

    /* Большие экраны */
    @media all and (min-width: 800px) {
      /* Мы инвертируем порядок первой боковой панели и основной и говорим главному элементу, чтобы он занимал вдвое большую ширину, чем две другие боковые панели
       */
      .main { flex: 2 0px; }
      .aside-1 { order: 1; }
      .main    { order: 2; }
      .aside-2 { order: 3; }
      .footer  { order: 4; }
    }


  <span>See the Pen <a href="https://codepen.io/chriscoyier/pen/vWEMWw">
  Demo Flexbox 3</a> by Chris Coyier  (<a href="https://codepen.io/chriscoyier">@chriscoyier</a>)
  on <a href="https://codepen.io">CodePen</a>.</span>



<!DOCTYPE html>
<html lang="en" >

<head>

  <meta charset="UTF-8">
  
<link rel="apple-touch-icon" type="image/png" href="https://cpwebassets.codepen.io/assets/favicon/apple-touch-icon-5ae1a0698dcc2402e9712f7d01ed509a57814f994c660df9f7a952f3060705ee.png" />
<meta name="apple-mobile-web-app-title" content="CodePen">

<link rel="shortcut icon" type="image/x-icon" href="https://cpwebassets.codepen.io/assets/favicon/favicon-aec34940fbc1a6e787974dcd360f2c6b63348d4b1f4e06c77743096d55480f33.ico" />

<link rel="mask-icon" type="image/x-icon" href="https://cpwebassets.codepen.io/assets/favicon/logo-pin-8f3771b1072e3c38bd662872f6b673a722f4b3ca2421637d5596661b4e2132cc.svg" color="#111" />


  <title>CodePen - Demo Flexbox 3</title>
  
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/normalize/5.0.0/normalize.min.css">

  
  
<style>
.wrapper {
  display: flex;  
  flex-flow: row wrap;
  font-weight: bold;
  text-align: center; 
}

.wrapper > * {
  padding: 10px;
  flex: 1 100%;
}

.header {
  background: tomato;
}

.footer {
  background: lightgreen;
}

.main {
  text-align: left;
  background: deepskyblue;
}

.aside-1 {
  background: gold;
}

.aside-2 {
  background: hotpink;
}

@media all and (min-width: 600px) {
  .aside { flex: 1 0 0; }
}

@media all and (min-width: 800px) {
  .main    { flex: 3 0px; }
  .aside-1 { order: 1; } 
  .main    { order: 2; }
  .aside-2 { order: 3; }
  .footer  { order: 4; }
}

body {
  padding: 2em; 
}
</style>

  
  
  
  <script>
  if (document.location.search.match(/type=embed/gi)) {
    window.parent.postMessage("resize", "*");
  }
</script>


</head>

<body translate="no" >
  <div class="wrapper">
  <header class="header">Header</header>
  <article class="main">
    <p>Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Vestibulum tortor quam, feugiat vitae, ultricies eget, tempor sit amet, ante. Donec eu libero sit amet quam egestas semper. Aenean ultricies mi vitae est. Mauris placerat eleifend leo.</p>  
  </article>
  <aside class="aside aside-1">Aside 1</aside>
  <aside class="aside aside-2">Aside 2</aside>
  <footer class="footer">Footer</footer>
</div>
  
  <script src='https://cdnjs.cloudflare.com/ajax/libs/jquery/2.1.3/jquery.min.js'></script>
<script src='https://cdnjs.cloudflare.com/ajax/libs/modernizr/2.8.3/modernizr.min.js'></script>
  
  

  <script src="https://cpwebassets.codepen.io/assets/editor/iframe/iframeRefreshCSS-4793b73c6332f7f14a9b6bba5d5e62748e9d1bd0b5c52d7af6376f3d1c625d7e.js"></script>
</body>

</html>
 

  <details>
  <summary><b>Префикс для Flexbox</b></summary>
  <!-- have to be followed by an empty line! -->
Flexbox требует префикса для лучшей поддержки в разных браузерах. Он не
только включает в себя предварительные настройки с префиксом вендора, в
нем есть совершенно разные имена свойств и значений. Это связано с тем,
что спецификации Flexbox со временем менялись, существуют [«старые»,
«tweener» и «новые»
версии](https://css-tricks.com/old-flexbox-and-new-flexbox/).

Возможно, лучший способ справиться с этим --- написать новый (и
последний) синтаксис и запустить свой CSS через
[Autoprefixer](https://css-tricks.com/autoprefixer/), который очень
хорошо справляется с fallback.

Кроме того, вот Sass @mixin, чтобы помочь с некоторыми префиксами,
который также дает вам представление о том, что нужно сделать:


    @mixin flexbox() {
      display: -webkit-box;
      display: -moz-box;
      display: -ms-flexbox;
      display: -webkit-flex;
      display: flex;
    }

    @mixin flex($values) {
      -webkit-box-flex: $values;
      -moz-box-flex:  $values;
      -webkit-flex:  $values;
      -ms-flex:  $values;
      flex:  $values;
    }

    @mixin order($val) {
      -webkit-box-ordinal-group: $val;  
      -moz-box-ordinal-group: $val;     
      -ms-flex-order: $val;     
      -webkit-order: $val;  
      order: $val;
    }

    .wrapper {
      @include flexbox();
    }

    .item {
      @include flex(1 200px);
      @include order(2);
    }

</details>
<details>
  <summary><b>Другие источники</b></summary>
  <!-- have to be followed by an empty line! -->



-   [Flexbox in the CSS
    specifications](http://www.w3.org/TR/css3-flexbox/)
-   [Flexbox at
    MDN](https://developer.mozilla.org/en-US/docs/CSS/Tutorials/Using_CSS_flexible_boxes)
-   [Flexbox at
    Opera](http://dev.opera.com/articles/view/flexbox-basics/)
-   [Diving into Flexbox by
    Bocoup](http://weblog.bocoup.com/dive-into-flexbox/)
-   [Mixing syntaxes for best browser support on
    CSS-Tricks](https://css-tricks.com/using-flexbox/)
-   [Flexbox by Raphael Goetter
    (FR)](http://www.alsacreations.com/tuto/lire/1493-css3-flexbox-layout-module.html)
-   [Flexplorer by Bennett Feely](http://bennettfeely.com/flexplorer/)


</details>

<details>
  <summary><b>Ошибки</b></summary>
  <!-- have to be followed by an empty line! -->


::: {.spoiler_text}
Flexbox, конечно, не без ошибок. Лучшая коллекция из них, которую я
видел, --- это [Flexbugs](https://github.com/philipwalton/flexbugs)
Филипа Уолтона и Грега Витворта. Это репозиторий с открытым исходным
кодом для отслеживания всех из них, поэтому я думаю, что лучше всего
просто сослаться на него.
</details>
<details>
  <summary><b>Поддержка в браузерах</b></summary>
  <!-- have to be followed by an empty line! -->

Разбита по «версии» flexbox:


-   (new) означает недавний синтаксис из спецификации (например
    **display: flex;**)
-   (tweener) означает странный неофициальный синтаксис с 2011 года
    (например **display: flexbox;**)
-   (old) означает старый синтаксис с 2009 года (например **display:
    box;**)


  <div class="caniuse">
              <div class="caniuse-header">
                <p>This browser support data is from <a href="https://caniuse.com/#feat=flexbox">Caniuse</a>, which has more detail. A number indicates that browser supports the feature at that version and up.</p>
              </div>
              <div class="caniuse-section">
                <h4>Desktop</h4>
                <table class="browser-support-table">
                  <thead>
                    <tr>
                      <th class="chrome"><span>Chrome</span></th>
                      <th class="firefox"><span>Firefox</span></th>
                      <th class="ie"><span>IE</span></th>
                      <th class="edge"><span>Edge</span></th>
                      <th class="safari"><span>Safari</span></th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr>
                      <td class="y yep" title="Chrome - "><span class="caniuse-agents-version version">21*</span></td>
                      <td class="y yep" title="Firefox - "><span class="caniuse-agents-version version">28</span></td>
                      <td class="a yep-nope yep-nope-partial" title="IE - "><span class="caniuse-agents-version version">11</span></td>
                      <td class="y yep" title="Edge - "><span class="caniuse-agents-version version">12</span></td>
                      <td class="y yep" title="Safari - "><span class="caniuse-agents-version version">6.1*</span></td>
                    </tr>
                </table>
              </div>
              <div class="caniuse-section">
                <h4>Mobile / Tablet</h4>
                <table class="browser-support-table">
                  <thead>
                    <tr>
                      <th class="and_chr"><span>Android Chrome</span></th>
                      <th class="and_ff"><span>Android Firefox</span></th>
                      <th class="android"><span>Android</span></th>
                      <th class="ios_saf"><span>iOS Safari</span></th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr>
                      <td class="y yep" title="Android Chrome - "><span class="caniuse-agents-version version">96</span></td>
                      <td class="y yep" title="Android Firefox - "><span class="caniuse-agents-version version">94</span></td>
                      <td class="y yep" title="Android - "><span class="caniuse-agents-version version">4.4</span></td>
                      <td class="y yep" title="iOS Safari - "><span class="caniuse-agents-version version">7.0-7.1*</span></td>
                    </tr>
                </table>
              </div>
            </div>
---------------------


Blackberry Browser 10+ поддерживает новый синтаксис.
</details>

Для получения дополнительной информации о том, как смешивать синтаксисы,
чтобы получить лучшую поддержку браузера, пожалуйста, обратитесь к [этой
статье (CSS-хитрости)](https://css-tricks.com/using-flexbox/) или [этой
статье
(DevOpera)](http://dev.opera.com/articles/view/advanced-cross-browser-flexbox/#fallbacks).

