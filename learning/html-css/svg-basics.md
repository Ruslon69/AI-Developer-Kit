# SVG: основы для верстки

SVG - это векторная графика. Ее удобно использовать для иконок, логотипов и простых декоративных элементов.

## Inline SVG

Inline SVG вставляется прямо в HTML.

```html
<svg width="24" height="24" viewBox="0 0 24 24" aria-hidden="true">
  <path d="M12 2L3 20h18L12 2Z" fill="currentColor" />
</svg>
```

Плюс: такую иконку легко красить через CSS.

```css
.icon {
  color: #4d5ae5;
}
```

## SVG Sprite

SVG sprite - это один файл с набором иконок. На странице можно подключать нужную иконку через `use`.

```html
<svg class="icon" width="24" height="24">
  <use href="./images/icons.svg#icon-menu"></use>
</svg>
```

## Symbol И Use

В sprite каждая иконка обычно лежит внутри `symbol`.

```html
<symbol id="icon-menu" viewBox="0 0 24 24">
  <path d="M3 6h18M3 12h18M3 18h18" />
</symbol>
```

`use` берет нужный `symbol` по `id`.

## ViewBox

`viewBox` задает внутреннюю систему координат SVG.

```html
<svg viewBox="0 0 24 24"></svg>
```

Если `viewBox` неправильный или отсутствует, иконка может обрезаться или странно масштабироваться.

## Fill И CurrentColor

`fill` отвечает за заливку.

```html
<path fill="currentColor" />
```

`currentColor` означает: взять цвет из CSS-свойства `color`.

```css
.icon {
  color: #2e2f42;
}
```

## Stroke

`stroke` отвечает за обводку.

```html
<path stroke="currentColor" fill="none" />
```

Для линейных иконок часто важны `stroke`, `stroke-width`, `stroke-linecap`.

## Почему SVG Иногда Не Красится

Частые причины:

- Внутри SVG уже прописан жесткий `fill="#000000"`.
- Цвет задан на `svg`, но внутри `path` стоит другой `fill`.
- Иконка использует `stroke`, а ты меняешь только `fill`.
- В sprite у `symbol` нет правильного `viewBox`.
- Путь к sprite или `id` иконки указан неверно.

## Практика

Возьми одну иконку и сделай так, чтобы она меняла цвет при hover:

```html
<a class="social-link" href="#">
  <svg class="social-icon" width="24" height="24">
    <use href="./images/icons.svg#icon-github"></use>
  </svg>
</a>
```

```css
.social-link {
  color: #2e2f42;
}

.social-link:hover,
.social-link:focus {
  color: #4d5ae5;
}

.social-icon {
  fill: currentColor;
}
```

Проверь:

- [ ] Путь к sprite правильный.
- [ ] `id` иконки совпадает.
- [ ] У иконки есть `viewBox` в sprite.
- [ ] Цвет меняется при hover/focus.
- [ ] Декоративная иконка не мешает доступности.
