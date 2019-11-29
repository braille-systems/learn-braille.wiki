**Обоснование липшицевости градиента** <br>
Елена Александровна просит показать, что мы применяем градиентный спуск не просто так. В [статье о градиентном спуске на machinelearning.ru](http://www.machinelearning.ru/wiki/index.php?title=%D0%9C%D0%B5%D1%82%D0%BE%D0%B4_%D0%B3%D1%80%D0%B0%D0%B4%D0%B8%D0%B5%D0%BD%D1%82%D0%BD%D0%BE%D0%B3%D0%BE_%D1%81%D0%BF%D1%83%D1%81%D0%BA%D0%B0) приведена теорема о сходимости: если градиент подчиняется условию Липшица, то метод непременно будет сходиться к минимуму. Нужно показать для наших моделей, что для градиента функции ошибки (функции стоимости) есть константа Липшица.
# Полезные материалы
* [Лемма: непрерывно дифференцируемая функция удовлетворяет условию Липшица - PDF](http://dfgm.math.msu.su/files/ivanov-tuzhilin/2015-2016/GeomMeasureTheory-8.pdf)
* [градиентный спуск для перцептрона - PDF](http://www.amse.ru/archive/courses/2006/nikolenko/notes-03-ann2.pdf)
* [Multiclass Perceptron Learning. Berkeley AI. YouTube](https://www.youtube.com/watch?v=SJ7xQB1UqEY)
# Липшицевость градиента перцептрона

<img src="https://latex.codecogs.com/svg.latex?\Large&space;x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" title="formula1" />