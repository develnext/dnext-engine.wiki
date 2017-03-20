- **class** `UX.Node`

Базовый класс для всех UI элементов.

---

#### Свойства

- [`id`](#id-string) - _идентификатор_
- [`visible`](#visible-bool) - _видимость_
- [`enabled`](#enabled-bool) - _доступность_
- [`focused`](#focused-bool) - _фокус на компоненте_
- [`style`](#style-string) - _css inline стиль_
- [`x`](#x-int) - _позиция x_
- [`y`](#y-int) - _позиция y_
- [`position`](#position-array) - _позиция x,y_
- [`width`](#width-int) - _ширина_
- [`height`](#height-int) - _высота_
- [`size`](#size-array) - _размеры - ширина + высота_

#### Методы

- [`show()`](#show)
- [`hide()`](#hide)
- [`toggle()`](#toggle)
- [`free()`](#free)
- [`toFront()`](#tofront)
- [`toBack()`](#toback)
- [`lookup()`](#lookup)
- [`lookupAll()`](#lookupall)