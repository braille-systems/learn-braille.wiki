**Обоснование липшицевости градиента** <br>
Елена Александровна просит показать, что мы применяем градиентный спуск не просто так. В [статье о градиентном спуске на machinelearning.ru](http://www.machinelearning.ru/wiki/index.php?title=%D0%9C%D0%B5%D1%82%D0%BE%D0%B4_%D0%B3%D1%80%D0%B0%D0%B4%D0%B8%D0%B5%D0%BD%D1%82%D0%BD%D0%BE%D0%B3%D0%BE_%D1%81%D0%BF%D1%83%D1%81%D0%BA%D0%B0) приведена теорема о сходимости (теорема 1): если градиент подчиняется условию Липшица, то метод непременно будет сходиться к минимуму. Нужно показать для наших моделей, что для градиента функции ошибки (функции стоимости) есть константа Липшица.
# Полезные материалы
* [Лемма: непрерывно дифференцируемая функция удовлетворяет условию Липшица - PDF](http://dfgm.math.msu.su/files/ivanov-tuzhilin/2015-2016/GeomMeasureTheory-8.pdf)
* [градиентный спуск для перцептрона - PDF](http://www.amse.ru/archive/courses/2006/nikolenko/notes-03-ann2.pdf)
* [Multiclass Perceptron Learning. Berkeley AI. YouTube](https://www.youtube.com/watch?v=SJ7xQB1UqEY)
# Липшицевость градиента перцептрона
<img src="https://latex.codecogs.com/svg.latex?\Large&space;\sphericalangle{W}\in\mathds{R}^{n+1},x\in\mathds{R}^n" title="formula1" /> <br>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;h_W(x)=heaviside(W\cdot{(1,x^T)})" title="formula2" /> <br>
Функция стоимости: <br>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;J(W|\{(x_i,y_i)\})=\frac{1}{2\cdot{train\_size}}\sum_{i=1}^{train\_size}{(W\cdot(1,x_i^T)-y_i)^2}" title="formula3" /> <br>
Компоненты градиента: <br>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;\frac{\partial{J}}{\partial{W_j}}=\frac{\sum_{i}{(W\cdot(1,x_i^T)-y_i)_j\cdot{x_{ij}}}}{train\_size}" title="formula4" /> <br>
Это усреднённое значение. Вклад одного тренировочного экземпляра <br>
<img src="https://latex.codecogs.com/svg.latex?\Large&space;\frac{\partial{J_i}}{\partial{W_j}}=(W\cdot(1,x_i^T)-y_i)_j\cdot{x_{ij}}" title="formula5" /> <br>
Докажем липшицевость этой функции. Её производная <img src="https://latex.codecogs.com/svg.latex?\Large&space;\frac{\partial^2{J_i}}{\partial{W_j^2}}=W\cdot(1,x_i^T)_j\cdot{x_{ij}}" title="formula6" /> непрерывно дифференцируема во всём пространстве параметров. Следовательно, она удовлетворяет условию Липшица с константой ..., поэтому в качестве константы Липшица для полной функции стоимости подходит максимум ... <br>