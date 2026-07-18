# Flexbox: короткое объяснение и практика

Flexbox помогает выстраивать элементы в ряд или колонку и управлять расстояниями между ними. Чаще всего он нужен для меню, карточек, кнопок, списков и блоков внутри секций.

## Main Axis И Cross Axis

У flex-контейнера есть две оси:

- `main axis` - главная ось, вдоль нее элементы идут по порядку.
- `cross axis` - поперечная ось, она идет перпендикулярно главной.

Если `flex-direction: row`, главная ось идет слева направо. Если `flex-direction: column`, главная ось идет сверху вниз.

## Display Flex

```css
.list {
  display: flex;
}
```

`display: flex` включается на родителе. Дочерние элементы становятся flex-элементами.

## Flex Direction

```css
.list {
  display: flex;
  flex-direction: row;
}
```

Частые значения:

- `row` - элементы в строку.
- `column` - элементы в колонку.
- `row-reverse` - строка в обратном порядке.
- `column-reverse` - колонка в обратном порядке.

## Justify Content

`justify-content` управляет элементами вдоль главной оси.

```css
.nav {
  display: flex;
  justify-content: space-between;
}
```

Полезные значения:

- `flex-start` - прижать к началу.
- `center` - поставить по центру.
- `space-between` - разнести по краям.
- `space-around` - добавить расстояние вокруг элементов.

## Align Items

`align-items` управляет элементами по поперечной оси.

```css
.button-row {
  display: flex;
  align-items: center;
}
```

Полезные значения:

- `stretch` - растянуть.
- `center` - выровнять по центру.
- `flex-start` - прижать к началу поперечной оси.
- `flex-end` - прижать к концу поперечной оси.

## Gap

`gap` задает расстояние между flex-элементами.

```css
.cards {
  display: flex;
  gap: 24px;
}
```

Лучше использовать `gap`, чем вручную добавлять `margin` каждому элементу.

## Flex Wrap

`flex-wrap` разрешает перенос элементов на новую строку.

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 24px;
}
```

Это полезно для карточек, которые должны переноситься на меньших экранах.

## Flex Grow, Shrink, Basis

```css
.card {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: 280px;
}
```

- `flex-grow` - может ли элемент занимать свободное место.
- `flex-shrink` - может ли элемент сжиматься.
- `flex-basis` - базовый размер до распределения свободного места.

Короткая запись:

```css
.card {
  flex: 1 1 280px;
}
```

## Типичные Ошибки

- Ставить `display: flex` на дочерний элемент вместо родителя.
- Путать `justify-content` и `align-items`.
- Ждать, что `justify-content` работает по горизонтали всегда, хотя ось зависит от `flex-direction`.
- Использовать много `margin`, когда проще поставить `gap`.
- Забывать `flex-wrap`, из-за чего появляется горизонтальный скролл.

## Небольшая Практика

Создай блок из трех карточек:

```html
<ul class="cards">
  <li class="card">HTML</li>
  <li class="card">CSS</li>
  <li class="card">Git</li>
</ul>
```

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

.card {
  flex: 1 1 220px;
}
```

Проверь:

- [ ] Карточки стоят в ряд на широком экране.
- [ ] Карточки переносятся на маленьком экране.
- [ ] Между карточками есть одинаковый `gap`.
- [ ] Горизонтальный скролл не появляется.
