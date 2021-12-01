 Автор оригинала:
                <span>
                  css-tricks.com
                </span></a></div> <div data-gallery-root="" lang="ru" class="tm-article-body"><div id="post-content-body" class="article-formatted-body article-formatted-body_version-1"><div xmlns="http://www.w3.org/1999/xhtml">Полное руководство по CSS flexbox. Это полное руководство объясняет все о flexbox, сосредотачиваясь на всех возможных свойствах для родительского элемента (контейнер flex) и дочерних элементов (элементы flex). Оно также включает в себя историю, демонстрации, шаблоны и таблицу поддержки браузеров.<br/>
<a name="habracut"></a><br/>
<div class="spoiler"><b class="spoiler_title">Background</b><div class="spoiler_text">Модуль Flexbox Layout (Flexible Box) (<a href="https://www.w3.org/TR/css-flexbox/">W3C Candidate Recommendation</a> от октября 2017 г.) направлен на обеспечение более эффективного способа размещения, выравнивания и распределения пространства между элементами в контейнере, даже если их размер неизвестен и / или динамичен (Flex значит «гибкий»).<br/>
<br/>
Основная идея flex layout состоит в том, чтобы дать контейнеру возможность изменять ширину / высоту его элементов (и порядок), чтобы наилучшим образом заполнить доступное пространство (главным образом, для отображения на всех типах устройств с любым размером экрана). Flex контейнер расширяет элементы, чтобы заполнить доступное свободное пространство, или сжимает их, чтобы предотвратить переполнение.<br/>
<br/>
Наиболее важно то, что макет flexbox не зависит от направления, в отличие от обычных макетов (block на вертикальной основе и inline на горизонтальной основе). Хотя они хорошо работают для страниц, им не хватает гибкости (без каламбура :-)) для поддержки больших или сложных приложений (особенно когда речь идет об изменении ориентации, изменении размера, растяжении, сжатии и т.д.).<br/>
<br/>
<b>Примечание</b>: Flexbox layout наиболее подходит для компонентов приложения и мелкомасштабных макетов, а Grid layout предназначен для макетов большего масштаба.<br/>
</div></div><br/>
<div class="spoiler"><b class="spoiler_title">Основы и терминология</b><div class="spoiler_text">Поскольку flexbox — это целый модуль, а не одно свойство, он включает в себя множество элементов с набором свойств. Некоторые из них предназначены для установки в контейнере (родительский элемент принято называть «flex контейнер»), в то время как другие предназначены для установки в дочерних элементах (так называемые «flex элементы»).<br/>
<br/>
Если «обычная» компоновка основана как на блочном, так и на inline направлениях, flex layout основана на «направлениях flex-flow». Пожалуйста, посмотрите на этот рисунок из спецификации, объясняющий основную идею гибкого макета.<br/>
<br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/ee/5h/1n/ee5h1np0idz_5_keo0y-jkklgc8.png"/><br/>
<br/>
Элементы будут расположены либо в направлении главной оси (<b>main axis</b> от <b>main-start</b> до <b>main-end</b>) или в направлении поперечной оси (<b>cross axis</b> от <b>cross-start</b> до <b>cross-end</b>).<br/>
<br/>
<ul>
<li><b>main axis</b> — главная ось flex контейнера — это основная ось, вдоль которой располагаются flex элементы. Будьте внимательны, эта ось не обязательна горизонтальная; это зависит от <b>flex-direction</b> свойства (см. ниже).</li>
<li><b>main-start | main-end</b> — flex элементы помещаются в контейнер, начиная с main-start и заканчивая main-end.</li>
<li><b>main size</b> — ширина или высота flex элемента, в зависимости от того, что находится в основном измерении. Определяется основным размером flex элементов т.е. свойством 'width' или 'height', в зависимости от того, что находится в основном измерении.</li>
<li><b>cross axis</b> — ось перпендикулярная главной оси, называется поперечной осью. Её направление зависит от направления главной оси.</li>
<li><b>cross-start | cross-end</b> — flex строки заполняются элементами и помещаются в контейнер, начиная от cross-start flex контейнера по направлению к cross-end.</li>
<li><b>cross size</b> — ширина или высота flex элемента. В зависимости от css свойства flex-direction, это ширина или высота элемента. Это всегда поперечный размер flex элементов.</li>
</ul><br/>
</div></div><br/>
<h2>Свойства для Родителя (flex контейнер)</h2><br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/ct/ui/-m/ctui-mc0cplausp0t7ij6sjswfe.png" data-width="50%"/><br/>
<br/>
<h4>display</h4><br/>
Определяет flex контейнер; inline или block в зависимости от заданного значения. Включает flex контекст для всех потомков первого уровня.<br/>
<br/>
<pre><code class="css">.container {
  display: flex; /* or inline-flex */
}</code></pre><br/>
Имейте в виду:<br/>
<br/>
Обратите внимание, что CSS-столбцы columns не влияют на flex контейнер.<br/>
<br/>
<h4>flex-direction</h4><br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/zj/ag/li/zjagliftfs3t_etwgtarymg1xua.png" data-width="50%"/><br/>
Устанавливает основную ось, таким образом определяя направление flex элементов, помещаемых в flex контейнер. Flexbox — это (помимо дополнительной упаковки) концепция однонаправленного макета. Думайте о flex элементах, как о первичных раскладках в горизонтальных рядах или вертикальных столбцах.<br/>
<br/>
<pre><code class="css">.container {
  flex-direction: row | row-reverse | column | column-reverse;
}</code></pre><br/>
<ul>
<li><b>row</b> (по умолчанию): слева направо в <b>ltr</b>; справа налево в <b>rtl</b></li>
<li><b>row-reverse</b> справа налево <b>ltr</b>; слева направо в <b>rtl</b></li>
<li><b>column</b>: так же, как и <b>row</b> но сверху вниз</li>
<li><b>column-reverse</b>: то же самое, <b>row-reverse</b> но снизу вверх</li>
</ul><br/>
<h4>flex-wrap</h4><br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/hx/ne/m5/hxnem5h4fkzov-kaa2dbungqu1a.png" data-width="50%"/><br/>
По умолчанию гибкие элементы будут пытаться уместиться на одной строке. Вы можете изменить это и позволить элементам переходить на новую строку по мере необходимости с помощью этого свойства.<br/>
<br/>
<pre><code class="css">.container{
  flex-wrap: nowrap | wrap | wrap-reverse;
}</code></pre><br/>
<ul>
<li><b>nowrap</b> (по умолчанию): все flex элементы будут в одной строке</li>
<li><b>wrap</b>: flex-элементы будут перенесены на несколько строк сверху вниз.</li>
<li><b>wrap-reverse</b>: flex-элементы будут перенесены на несколько строк снизу вверх.</li>
</ul><br/>
Посмотреть визуальные демоверсии поведения flex-wrap можно <a href="https://css-tricks.com/almanac/properties/f/flex-wrap/">здесь</a>.<br/>
<br/>
<h4>flex-flow (Применяется к: родительскому элементу flex-контейнера)</h4><br/>
Это сокращение для <b>flex-direction</b> и <b>flex-wrap</b> свойств, которые вместе определяют основные и поперечные оси flex контейнера. Значением по умолчанию является <b>row nowrap</b>.<br/>
<br/>
<pre><code class="css">flex-flow: &lt;‘flex-direction’> || &lt;‘flex-wrap’></code></pre><br/>
<h4>justify-content</h4><br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/xz/jd/01/xzjd012ys6chgniakzq2rrxkcko.png" data-width="50%"/><br/>
<br/>
Это свойство определяет выравнивание вдоль главной оси. Оно помогает распределить дополнительный остаток свободного пространства, когда-либо все flex элементы в строке негибкие, либо гибкие, но достигли своего максимального размера. Это также обеспечивает некоторый контроль над выравниванием элементов, когда они переполняют линию.<br/>
<br/>
<pre><code class="css">.container {
  justify-content: flex-start | flex-end | center | space-between | space-around | space-evenly | start | end | left | right ... + safe | unsafe;
}</code></pre><br/>
<ul>
<li><b>flex-start</b> (по умолчанию): элементы сдвинуты в начало flex-direction направления.</li>
<li><b>flex-end</b>: элементы сдвинуты ближе к концу flex направления.</li>
<li><b>start</b>: элементы сдвинуты к началу <b>writing-mode</b> направления.</li>
<li><b>end</b>: элементы сдвинуты в конце <b>writing-mode</b> направления.</li>
<li><b>left</b>: элементы сдвинуты по направлению к левому краю контейнера, если это не имеет смысла <b>flex-direction</b>, тогда он ведет себя как <b>start</b>.</li>
<li><b>right</b>: элементы сдвинуты по направлению к правому краю контейнера, если это не имеет смысла <b>flex-direction</b>, тогда он ведет себя как <b>start</b>.</li>
<li><b>center</b>: элементы центрированы вдоль линии</li>
<li><b>space-between</b>: элементы равномерно распределены по линии; первый элемент находится в начале строки, последний элемент в конце строки</li>
<li><b>space-around</b>: элементы равномерно распределены по линии с одинаковым пространством вокруг них. Обратите внимание, что визуально пространства не равны, так как все элементы имеют одинаковое пространство с обеих сторон. Первый элемент будет иметь одну единицу пространства напротив края контейнера, но две единицы пространства между следующим элементом, потому что у следующего элемента есть свой собственный интервал, который применяется.</li>
<li><b>space-evenly</b>: элементы распределяются таким образом, чтобы расстояние между любыми двумя элементами (и расстояние до краев) было одинаковым.</li>
</ul><br/>
Обратите внимание, что поддержка браузером этих значений имеет свои нюансы. Например, <b>space-between</b> никогда не получал поддержку Edge, а start / end / left / right еще нет в Chrome. В MDN <a href="https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content">есть подробные графики</a>. Самые безопасные значения это <b>flex-start</b>, <b>flex-end</b> и <b>center</b>.<br/>
<br/>
Есть также два дополнительных ключевых слова, которые вы можете связать с этими значениями: <b>safe</b> и <b>unsafe</b>. Использование <b>safe</b> гарантирует, что как бы вы ни занимались этим типом позиционирования, вы не сможете расположить элемент таким образом, чтобы он отображался за пределами экрана (например, сверху) так, чтобы содержимое тоже не могло быть прокручено (это называется «потеря данных»).<br/>
<br/>
<h4>align-items</h4><br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/ly/98/fw/ly98fwyuawpbr2cxemrzvaq7llg.png" data-width="50%"/><br/>
<br/>
Это свойство определяет поведение по умолчанию того, как flex элементы располагаются вдоль поперечной оси на текущей линии. Думайте об этом как о justify-content версии для поперечной оси (перпендикулярной главной оси).<br/>
<br/>
<pre><code class="css">.container {
  align-items: stretch | flex-start | flex-end | center | baseline | first baseline | last baseline | start | end | self-start | self-end + ... safe | unsafe;
}</code></pre><br/>
<br/>
<ul>
<li><b>stretch</b> (по умолчанию): растягивать, чтобы заполнить контейнер (все еще соблюдаются min-width / max-width)</li>
<li><b>flex-start</b> / <b>start</b> / <b>self-start</b>: элементы размещаются в начале поперечной оси. Разница между ними невелика и заключается в соблюдении <b>flex-direction</b> правил или <b>writing-mode</b> правил.</li>
<li><b>flex-end</b> / <b>end</b> / <b>self-end</b>: элементы располагаются в конце поперечной оси. Разница опять-таки тонкая и заключается в соблюдении <b>flex-direction</b> или <b>writing-mode</b> правил.</li>
<li><b>center</b>: элементы центрированы по поперечной оси</li>
<li><b>baseline</b>: элементы выровнены, по их базовой линии</li>
</ul><br/>
<b>safe</b> и <b>unsafe</b> ключевые слова модификаторов могут быть использованы в сочетании со всеми из этих ключевых слов (<a href="https://developer.mozilla.org/en-US/docs/Web/CSS/align-items">хотя это поддерживается не всеми браузерами</a>), это помогает предотвратить выравнивание элементов таким образом, что содержание становится недоступным.<br/>
<br/>
<h4>align-content</h4><br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/zb/7p/ks/zb7pksbln4quexonunaotjfkztg.png" data-width="50%"/><br/>
<br/>
Это свойство выравнивает линии в пределах flex контейнера, когда есть дополнительное пространство на поперечной оси, подобно тому, как <b>justify-content</b> выравнивает отдельные элементы в пределах главной оси.<br/>
<br/>
<b>Примечание</b>: это свойство не действует, когда есть только одна строка flex элементов.<br/>
<br/>
<pre><code class="css">.container {
  align-content: flex-start | flex-end | center | space-between | space-around | space-evenly | stretch | start | end | baseline | first baseline | last baseline + ... safe | unsafe;
}</code></pre><br/>
<ul>
<li><b>flex-start</b> / <b>start</b>: элементы, сдвинуты в начало контейнера. Более поддерживаемый <b>flex-start</b> использует, <b>flex-direction</b> в то время как <b>start</b> использует <b>writing-mode</b> направление.</li>
<li><b>flex-end</b> / <b>end</b>: элементы, сдвинуты в конец контейнера. Более поддерживаемый <b>flex-end</b> использует <b>flex-direction</b> в то время как <b>end</b> использует <b>writing-mode</b> направление.</li>
<li><b>center</b>: элементы выровнены по центру в контейнере</li>
<li><b>space-between</b>: элементы равномерно распределены; первая строка находится в начале контейнера, а последняя — в конце</li>
<li><b>space-around</b>: элементы равномерно распределены с равным пространством вокруг каждой строки</li>
<li><b>space-evenly</b>: элементы распределены равномерно, вокруг них одинаковое пространство</li>
<li><b>stretch</b> (по умолчанию): линии растягиваются, чтобы занять оставшееся пространство</li>
</ul><br/>
<b>safe</b> и <b>unsafe</b> ключевые слова модификаторов могут быть использованы в сочетании со всеми из этих ключевых слов (хотя это поддерживается не всеми браузерами), это помогает предотвратить выравнивание элементов таким образом, что содержание становится недоступным.<br/>
<br/>
<h2>Свойства для первых дочерних элементов(flex элементы)</h2><br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/pf/dc/jd/pfdcjdsndiajndz_gt9iooph6l0.png" data-width="50%"/><br/>
<br/>
<h4>order</h4><br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/ew/kp/21/ewkp217zkdb6o9porlqn6v-m_9e.png" data-width="50%"/><br/>
<br/>
По умолчанию flex элементы располагаются в исходном порядке. Однако свойство <b>order</b> управляет порядком их появления в контейнере flex.<br/>
<br/>
<pre><code class="css">.item {
  order: &lt;integer>; /* default is 0 */
}</code></pre><br/>
<h4>flex-grow</h4><br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/vl/hq/0o/vlhq0oz-dbb7mdo_yiszgomnw_i.png" data-width="50%"/><br/>
<br/>
Это свойство определяет способность flex элемента растягиваться в случае необходимости. Оно принимает значение от нуля, которое служит пропорцией. Это свойство, какое количество доступного пространства внутри гибкого контейнера должен занимать элемент.<br/>
<br/>
Если для всех элементов <b>flex-grow</b> установлено значение 1, оставшееся пространство в контейнере будет равномерно распределено между всеми дочерними элементами. Если один из дочерних элементов имеет значение 2, этот элемент займет в два раза больше места, чем остальные (или попытается, по крайней мере).<br/>
<br/>
<pre><code class="css">.item {
  flex-grow: &lt;number>; /* default 0 */
}</code></pre><br/>
Отрицательные числа не поддерживаются.<br/>
<br/>
<h4>flex-shrink</h4><br/>
Это свойство определяет способность гибкого элемента сжиматься при необходимости.<br/>
<br/>
<pre><code class="css">.item {
  flex-shrink: &lt;number>; /* default 1 */
}</code></pre><br/>
Отрицательные числа не поддерживаются.<br/>
<br/>
<h4>flex-basis</h4><br/>
Это свойство определяет размер элемента по умолчанию перед распределением оставшегося пространства. Это может быть длина (например, 20%, 5rem и т.д.) Или ключевое слово. Ключевое слово <b>auto</b> означает «смотри на мое width или height свойство». Ключевое слово <b>content</b> означает «размер на основе содержимого элемента» — это ключевое слово все еще не очень хорошо поддерживается, так что трудно проверить что для него используется <b>max-content</b>, <b>min-content</b> или <b>fit-content</b>.<br/>
<br/>
<pre><code class="css">.item {
  flex-basis: &lt;length> | auto; /* default auto */
}</code></pre><br/>
Если установлено значение <b>0</b>, дополнительное пространство вокруг содержимого не учитывается. Если установлено значение <b>auto</b>, дополнительное пространство распределяется в зависимости от его <b>flex-grow</b> значения. <div class="spoiler"><b class="spoiler_title">Смотрите этот рисунок.</b><div class="spoiler_text"><img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/td/1a/zg/td1azgcwd1gpgzcvw-zmtv9ppf4.png"/><br/>
</div></div><br/>
<h4>flex</h4><br/>
Это сокращение для использования <b>flex-grow</b>, <b>flex-shrink</b> и <b>flex-basis</b> вместе. Второй и третий параметры (<b>flex-shrink</b> и <b>flex-basis</b>) являются необязательными. По умолчанию это <b>0</b> <b>1</b> <b>auto</b>.<br/>
<br/>
<pre><code class="css">.item {
  flex: none | [ &lt;'flex-grow'> &lt;'flex-shrink'>? || &lt;'flex-basis'> ]
}</code></pre><br/>
<b>Рекомендуется использовать это сокращенное свойство</b>, а не устанавливать отдельные свойства. Это сокращение разумно устанавливает другие значения.<br/>
<br/>
<h4>align-self</h4><br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/ec/sk/jw/ecskjwbkcegv-4e6huzl9i7_3p0.png" data-width="50%"/><br/>
<br/>
Это свойство позволяет переопределить выравнивание по умолчанию (или указанное с помощью <b>align-items</b>) для отдельных элементов flex.<br/>
Пожалуйста, смотрите <b>align-items</b> свойство, чтобы понять доступные значения.<br/>
<br/>
<pre><code class="css">.item {
  align-self: auto | flex-start | flex-end | center | baseline | stretch;
}</code></pre><br/>
Обратите внимание что свойства <b>float</b>, <b>clear</b> и <b>vertical-align</b> не влияют на flex элементы.<br/>
<br/>
<h2>Примеры</h2><br/>
Давайте начнем с очень простого примера, решающего почти ежедневную проблему: идеальное центрирование. Самое простое решение для этой задачи — это использовать flexbox.<br/>
<br/>
<pre><code class="css">.parent {
  display: flex;
  height: 300px; /* Или что угодно */
}

.child {
  width: 100px;  /* Или что угодно */
  height: 100px; /* Или что угодно */
  margin: auto;  /* Магия! */
}</code></pre><br/>
Так происходит благодаря тому, что свойство вертикального выравнивания margin установленное в <b>auto</b> во flex контейнере, поглощает дополнительное пространство. Таким образом, установка margin в <b>auto</b> сделает объект идеально отцентрированным по обеим осям.<br/>
<br/>
Теперь давайте используем еще несколько свойств. Рассмотрим список из 6 элементов, все с фиксированными размерами, но могут быть и авторазмеры. Мы хотим, чтобы они были равномерно распределены по горизонтальной оси, чтобы при изменении размера браузера все масштабировалось хорошо и без медиа запросов.<br/>
<br/>
<pre><code class="css">.flex-container {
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
}</code></pre><br/>
Готово. Все остальное — это просто стайлинг.<br/>
<br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/jt/qm/ux/jtqmuxfqwpoxui62ydnowxvbyyy.png"/><br/>
<br/>
Если изменить разрешение экрана ли масштаб, то будет так:<br/>
<br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/rg/c2/3o/rgc23ocq6hcvzwdc3kpuymzs5v0.png"/><br/>
<br/>
Давайте попробуем что-нибудь еще. Представьте, что у нас есть выровненные по правому краю элементы навигации в верхней части нашего веб-сайта, но мы хотим, чтобы они были выровнены по ширине на экранах среднего размера и располагались в один столбец на небольших устройствах. Это достаточно просто.<br/>
<br/>
<pre><code class="css">/* Большие экраны */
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
}</code></pre><br/>
<div class="spoiler"><b class="spoiler_title">Большие экраны</b><div class="spoiler_text"><img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/jz/mq/hs/jzmqhs_c4iibxgwiu6wkjmzre2c.png"/><br/>
</div></div><div class="spoiler"><b class="spoiler_title">Средние экраны</b><div class="spoiler_text"><img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/a5/hs/jk/a5hsjkkl8moyaevhpbhl2zlxthc.png"/><br/>
</div></div><div class="spoiler"><b class="spoiler_title">Маленькие экраны</b><div class="spoiler_text"><img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/w_/7k/kf/w_7kkfosc8y20i__sgmwkunj-pi.png"/><br/>
</div></div><br/>
Давайте попробуем что-то еще лучше, играя с гибкостью flex элементов! Как насчет 3-колоночного макета в полную высоту страницы с хедором и футером. И не зависит от исходного порядка элементов.<br/>
<br/>
<pre><code class="css">.wrapper {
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
}</code></pre><br/>
<div class="spoiler"><b class="spoiler_title">Большие экраны</b><div class="spoiler_text"><img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/qe/ly/sd/qelysdi7jifhp7byfzuktsr4cle.png"/><br/>
</div></div><div class="spoiler"><b class="spoiler_title">Средние экраны</b><div class="spoiler_text"><img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/7x/qh/6q/7xqh6qxavlg7jyvyszt-1kek98g.png"/><br/>
</div></div><div class="spoiler"><b class="spoiler_title">Маленькие экраны</b><div class="spoiler_text"><img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/hu/fl/pb/huflpbtoglbtnq5gj3ngza8tba8.png"/><br/>
</div></div><br/>
<div class="spoiler"><b class="spoiler_title">Префикс для Flexbox</b><div class="spoiler_text">Flexbox требует префикса для лучшей поддержки в разных браузерах. Он не только включает в себя предварительные настройки с префиксом вендора, в нем есть совершенно разные имена свойств и значений. Это связано с тем, что спецификации Flexbox со временем менялись, существуют <a href="https://css-tricks.com/old-flexbox-and-new-flexbox/">«старые», «tweener» и «новые» версии</a>.<br/>
<br/>
Возможно, лучший способ справиться с этим — написать новый (и последний) синтаксис и запустить свой CSS через <a href="https://css-tricks.com/autoprefixer/">Autoprefixer</a>, который очень хорошо справляется с fallback.<br/>
<br/>
Кроме того, вот Sass @mixin, чтобы помочь с некоторыми префиксами, который также дает вам представление о том, что нужно сделать:<br/>
<br/>
<pre><code class="css">@mixin flexbox() {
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
}</code></pre><br/>
</div></div><div class="spoiler"><b class="spoiler_title">Другие источники</b><div class="spoiler_text"><ul>
<li><a href="http://www.w3.org/TR/css3-flexbox/">Flexbox in the CSS specifications</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/CSS/Tutorials/Using_CSS_flexible_boxes">Flexbox at MDN</a></li>
<li><a href="http://dev.opera.com/articles/view/flexbox-basics/">Flexbox at Opera</a></li>
<li><a href="http://weblog.bocoup.com/dive-into-flexbox/">Diving into Flexbox by Bocoup</a></li>
<li><a href="https://css-tricks.com/using-flexbox/">Mixing syntaxes for best browser support on CSS-Tricks</a></li>
<li><a href="http://www.alsacreations.com/tuto/lire/1493-css3-flexbox-layout-module.html">Flexbox by Raphael Goetter (FR)</a></li>
<li><a href="http://bennettfeely.com/flexplorer/">Flexplorer by Bennett Feely</a></li>
</ul><br/>
</div></div><div class="spoiler"><b class="spoiler_title">Ошибки</b><div class="spoiler_text">Flexbox, конечно, не без ошибок. Лучшая коллекция из них, которую я видел, — это <a href="https://github.com/philipwalton/flexbugs">Flexbugs</a> Филипа Уолтона и Грега Витворта. Это репозиторий с открытым исходным кодом для отслеживания всех из них, поэтому я думаю, что лучше всего просто сослаться на него.<br/>
</div></div><br/>
<h2>Поддержка в браузерах</h2><br/>
Разбита по «версии» flexbox:<br/>
<br/>
<ul>
<li>(new) означает недавний синтаксис из спецификации (например <b>display: flex;</b>)</li>
<li>(tweener) означает странный неофициальный синтаксис с 2011 года (например <b>display: flexbox;</b>)</li>
<li>(old) означает старый синтаксис с 2009 года (например <b>display: box;</b>)</li>
</ul><br/>
<img src="/img/image-loader.svg" data-src="https://habrastorage.org/webt/mj/-y/hk/mj-yhklt6ewf_cpllgknye2aomq.png"/><br/>
<br/>
Blackberry Browser 10+ поддерживает новый синтаксис.<br/>
<br/>
Для получения дополнительной информации о том, как смешивать синтаксисы, чтобы получить лучшую поддержку браузера, пожалуйста, обратитесь к <a href="https://css-tricks.com/using-flexbox/">этой статье (CSS-хитрости)</a> или <a href="http://dev.opera.com/articles/view/advanced-cross-browser-flexbox/#fallbacks">этой статье (DevOpera)</a>.</div></div> <!----> <!----></div> <div class="tm-article-presenter__meta"><div class="tm-separated-list tm-article-presenter__meta-list"><span class="tm-separated-list__title">Теги:</span> <ul class="tm-separated-list__list"><li class="tm-separated-list__item"><a href="/ru/search/?target_type=posts&amp;order=relevance&amp;q=%5Bcss%5D" class="tm-tags-list__link">css</a></li><li class="tm-separated-list__item"><a href="/ru/search/?target_type=posts&amp;order=relevance&amp;q=%5Bhtml%5D" class="tm-tags-list__link">html</a></li><li class="tm-separated-list__item"><a href="/ru/search/?target_type=posts&amp;order=relevance&amp;q=%5Bflexbox%5D" class="tm-tags-list__link">flexbox</a></li></ul></div> <div class="tm-separated-list tm-article-presenter__meta-list"><span class="tm-separated-list__title">Хабы:</span> <ul class="tm-separated-list__list"><li class="tm-separated-list__item"><a href="/ru/hub/web_design/" class="tm-hubs-list__link">