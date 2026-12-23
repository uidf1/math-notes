# Математика для ML — конспект Недели 1

## 1. Математический анализ (Calculus)

### Интеграл и связь с производной (3Blue1Brown, Ch. 1)
- **Главная идея:** если трудно посчитать величину целиком, разбиваем её на очень маленькие кусочки и складываем их сумму.
- **Площадь круга через кольца:** если «размотать» тонкие концентрические кольца радиуса $r$ и толщины $dr$ в полоски длиной $2\pi r$, они образуют треугольник с основанием $R$ и высотой $2\pi R$:
  $$S_\triangle = \frac{1}{2}bh = \frac{1}{2} \cdot R \cdot 2\pi R = \pi R^2$$
- **Универсальная формула приращения площади** под графиком функции $f(x)$ (например, $f(x) = x^2$):
  $$dA \approx f(x)\,dx \implies \frac{dA}{dx} \approx f(x)$$
  Чем меньше шаг $dx \to 0$, тем точнее приближение; $\frac{dA}{dx}$ — это производная функции площади $A(x)$.

### Смысл производной (3Blue1Brown, Ch. 2)
- **Скорость** — отношение изменения расстояния ($ds$) к изменению времени ($dt$). Например, между точками $(3\text{ с},\ 20\text{ м})$ и $(3.01\text{ с},\ 20.21\text{ м})$:
  $$\frac{ds}{dt} = \frac{20.21 - 20}{3.01 - 3}$$
- **Общее определение производной** (сжимаем шаг так, чтобы $dt \to 0$, но $dt \neq 0$):
  $$\frac{ds}{dt}(t) = \frac{s(t + dt) - s(t)}{dt}$$
- **Пример для $s(t) = t^3$ в точке $t = 2$:**
  $$\frac{ds}{dt}(2) = \frac{(2 + dt)^3 - 2^3}{dt} = \frac{2^3 + 3\cdot 2^2 dt + 3\cdot 2(dt)^2 + (dt)^3 - 2^3}{dt} = 3\cdot 2^2 + 6\,dt + (dt)^2 \xrightarrow{dt \to 0} 12$$
  В общем виде: $\frac{ds}{dt}(t) = 3t^2$.
- **Смысл своими словами:** производная — это мгновенная скорость изменения функции (темп изменения выхода при крошечном сдвиге входа). Для графика пути она даёт саму скорость.

### Базовые правила дифференцирования (практика Недели 1)
- Константа отдельно: $(c)' = 0$, константа-множитель: $(c \cdot f(x))' = c \cdot f'(x)$
- Степень (работает для корней $x^{1/2}$ и дробей $x^{-n}$): $(x^n)' = n x^{n-1}$
- Экспонента: $(e^x)' = e^x$
- Произведение: $(uv)' = u'v + uv'$
- Сложная функция (Chain Rule): $(f(g(x)))' = f'(g(x)) \cdot g'(x)$

---

## 2. Линейная алгебра

### Векторы и базовые операции
- **Сложение векторов** (геометрически — правило треугольника / «хвост к голове»):
  $$\begin{bmatrix} 1 \\ 2 \end{bmatrix} + \begin{bmatrix} 3 \\ -1 \end{bmatrix} = \begin{bmatrix} 4 \\ 1 \end{bmatrix}, \qquad \begin{bmatrix} x_1 \\ y_1 \end{bmatrix} + \begin{bmatrix} x_2 \\ y_2 \end{bmatrix} = \begin{bmatrix} x_1 + x_2 \\ y_1 + y_2 \end{bmatrix}$$
- **Умножение на константу (скаляр):**
  $$2\begin{bmatrix} 2 \\ 2 \end{bmatrix} = \begin{bmatrix} 4 \\ 4 \end{bmatrix}, \qquad 2\begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} 2x \\ 2y \end{bmatrix}$$

### Базис, линейная комбинация и линейные преобразования
- **Базисные векторы:** $\hat{i} = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$ и $\hat{j} = \begin{bmatrix} 0 \\ 1 \end{bmatrix}$. Например, точка $(3, -2)$ записывается как $3\hat{i} + (-2)\hat{j}$.
- **Линейная комбинация:** $a\vec{v} + b\vec{w}$. Все векторы, которые можно так получить при любых $a$ и $b$, образуют **span** (линейную оболочку).
- **Преобразование через новые координаты базиса:** если $\hat{i} \to \begin{bmatrix} 1 \\ -2 \end{bmatrix}$ и $\hat{j} \to \begin{bmatrix} 3 \\ 0 \end{bmatrix}$, то любой вектор преобразуется так:
  $$\begin{bmatrix} x \\ y \end{bmatrix} \to x\begin{bmatrix} 1 \\ -2 \end{bmatrix} + y\begin{bmatrix} 3 \\ 0 \end{bmatrix} = \begin{bmatrix} x + 3y \\ -2x + 0y \end{bmatrix}$$

### Умножение матрицы на вектор и на матрицу
- **Общая формула** (столбцы матрицы — новые положения $\hat{i}$ и $\hat{j}$):
  $$\begin{bmatrix} a & b \\ c & d \end{bmatrix}\begin{bmatrix} x \\ y \end{bmatrix} = x\begin{bmatrix} a \\ c \end{bmatrix} + y\begin{bmatrix} b \\ d \end{bmatrix} = \begin{bmatrix} ax + by \\ cx + dy \end{bmatrix}$$
- **Числовой пример:**
  $$\begin{bmatrix} 3 & 2 \\ -2 & 1 \end{bmatrix}\begin{bmatrix} 5 \\ 7 \end{bmatrix} = 5\begin{bmatrix} 3 \\ -2 \end{bmatrix} + 7\begin{bmatrix} 2 \\ 1 \end{bmatrix} = \begin{bmatrix} 29 \\ -3 \end{bmatrix}$$
- **Умножение матриц** (композиция преобразований, сначала действует правая $M_2$, потом левая $M_1$):
  $$\begin{bmatrix} 0 & 2 \\ 1 & 0 \end{bmatrix}\begin{bmatrix} 1 & -2 \\ 1 & 0 \end{bmatrix} = \begin{bmatrix} 2 & 0 \\ 1 & -2 \end{bmatrix}$$
  Проверка первого столбца результата:
  $$\begin{bmatrix} 0 & 2 \\ 1 & 0 \end{bmatrix}\begin{bmatrix} 1 \\ 1 \end{bmatrix} = 1\begin{bmatrix} 0 \\ 1 \end{bmatrix} + 1\begin{bmatrix} 2 \\ 0 \end{bmatrix} = \begin{bmatrix} 2 \\ 1 \end{bmatrix}$$

---

## 3. Частные производные и градиент

**Градиент** — это вектор, координатами которого являются **частные производные** функции по каждой переменной:
$$\nabla f(x_0, y_0) = \begin{bmatrix} f'_x(x_0, y_0) \\ f'_y(x_0, y_0) \end{bmatrix}$$

### Практика
1. $f(x, y) = 3x^2 + 5xy - 4y^3$
   $$\frac{\partial f}{\partial x} = 6x + 5y, \qquad \frac{\partial f}{\partial y} = 5x - 12y^2$$
2. $f(x, y) = x^2 + 2xy + 3y^2$, найти $\nabla f(1, 2)$:
   $$\frac{\partial f}{\partial x} = 2x + 2y, \quad \frac{\partial f}{\partial y} = 2x + 6y \implies \nabla f(x, y) = \begin{bmatrix} 2x + 2y \\ 2x + 6y \end{bmatrix}, \quad \nabla f(1, 2) = \begin{bmatrix} 6 \\ 14 \end{bmatrix}$$
3. **Шаг градиентного спуска:** $f(x, y) = x^2 + y^2$, точка $\vec{p} = \begin{bmatrix} 3 \\ -4 \end{bmatrix}$, шаг $\eta = 0.1$:
   $$\nabla f(x, y) = \begin{bmatrix} 2x \\ 2y \end{bmatrix} \implies \nabla f(3, -4) = \begin{bmatrix} 6 \\ -8 \end{bmatrix}$$
   $$\vec{p}_{\text{н}} = \vec{p} - \eta \nabla f(\vec{p}) = \begin{bmatrix} 3 \\ -4 \end{bmatrix} - 0.1\begin{bmatrix} 6 \\ -8 \end{bmatrix} = \begin{bmatrix} 3 \\ -4 \end{bmatrix} - \begin{bmatrix} 0.6 \\ -0.8 \end{bmatrix} = \begin{bmatrix} 2.4 \\ -3.2 \end{bmatrix}$$
   Значение функции (ошибки) упало с $f(3, -4) = 25$ до $f(2.4, -3.2) = 16$.
