# Debugging Basics: как искать ошибки в JavaScript

Debugging - это спокойный поиск причины ошибки. Главное правило: проверяй по шагам, а не меняй код наугад.

## Чтение Ошибок Консоли

Открой DevTools в браузере и посмотри вкладку Console.

Обычно ошибка подсказывает:

- тип ошибки;
- сообщение;
- файл;
- строку кода.

Пример:

```text
Cannot read properties of null (reading 'addEventListener')
```

Это часто значит: JavaScript не нашел элемент в HTML.

## Console Log

`console.log` помогает увидеть, что реально хранится в переменной.

```js
const button = document.querySelector(".js-button");

console.log(button);
```

Если в консоли `null`, значит селектор не нашел элемент.

## Проверка Значений

Проверяй данные перед использованием:

```js
console.log("userName:", userName);
console.log("items:", items);
```

Хороший `console.log` должен отвечать на вопрос: "Что сейчас лежит в этой переменной?"

## Проверка Селекторов

Частая ошибка новичка - класс в HTML и селектор в JS не совпадают.

```html
<button class="js-open-modal">Open</button>
```

```js
const openButton = document.querySelector(".js-open-modal");
```

Проверь:

- есть ли точка перед классом;
- нет ли опечатки;
- существует ли элемент на странице;
- подключен ли JS после HTML или с `defer`.

## Undefined И Null

- `undefined` - значение не задано.
- `null` - значения нет специально или элемент не найден.

Пример:

```js
const title = document.querySelector(".title");
console.log(title); // null, если элемента нет
```

## Последовательность Поиска Ошибки

1. Прочитай ошибку в консоли.
2. Найди файл и строку.
3. Проверь переменные через `console.log`.
4. Проверь селекторы и HTML.
5. Проверь порядок подключения script.
6. Исправь одну причину.
7. Обнови страницу и проверь снова.

## Практика

Найди ошибку:

```html
<button class="js-btn">Click</button>
```

```js
const button = document.querySelector(".js-button");

button.addEventListener("click", () => {
  console.log("Clicked");
});
```

Подсказка: сравни класс в HTML и селектор в JS.

Проверь:

- [ ] Ошибка в консоли понятна.
- [ ] Селектор исправлен.
- [ ] `console.log(button)` показывает элемент, а не `null`.
- [ ] Клик по кнопке работает.
- [ ] После проверки лишние `console.log` убраны.
