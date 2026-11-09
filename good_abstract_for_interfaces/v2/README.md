# Выявляем хорошие абстракции для интерфейсов - 2

## 1. Три интерфейса: ISP, но не Shallow

### 1.1. `sort.Interface` (stdlib), 3 метода

```go
type Interface interface {
    Len() int
    Less(i, j int) bool
    Swap(i, j int)
}
```

Одна роль: «индексируемая последовательность, которую можно упорядочить». Меньше трёх методов не получится: без `Len` не знаем границ, без `Less` порядка, без `Swap` не переставить. Лишнего тоже нет, поэтому это и ISP, и не Shallow.

### 1.2. `slog.Handler` (stdlib), 4 метода

```go
type Handler interface {
    Enabled(context.Context, Level) bool
    Handle(context.Context, Record) error
    WithAttrs(attrs []Attr) Handler
    WithGroup(name string) Handler
}
```

Одна роль: «бэкенд структурированного логирования». Все четыре метода нужны, и они согласованы: проверить уровень, записать, получить обогащённую копию двумя способами. Усечь до одного `Handle` нельзя, иначе пропадут дешёвая фильтрация и контекстные атрибуты.

### 1.3. Свой `Store`: Get / Put / Delete

```go
type Store interface {
    Get(ctx context.Context, key string) (val []byte, ok bool, err error)
    Put(ctx context.Context, key string, val []byte) error
    Delete(ctx context.Context, key string) error
}
```

Одна роль: «ключ-значение». В нём ровно то, что нужно для полной работы (чтение, запись, удаление), без `List`, `Scan` и `Transaction`, которые нужны не всем клиентам. 

## 2. Два примера Closure of Operations

Операция замкнута, если тип результата совпадает с типом входа: `T op T → T`.

### 2.1. `Money.Add`: значение замкнуто на сложение

```go
type Money struct{ Amount int64 } // минорные единицы, одна валюта

func (m Money) Add(o Money) Money { return Money{m.Amount + o.Amount} }

var Zero Money // Null Object: нейтральный элемент сложения

func Sum(ms ...Money) Money {
    total := Zero
    for _, m := range ms {
        total = total.Add(m) // Composite: любое число значений сводится к одному
    }
    return total
}
```

Это моноид: есть ассоциативная операция и нейтральный элемент. Поэтому `Sum` работает для любого количества значений, включая ноль, и не нужны ни `nil`-проверки, ни ошибки.

Ограничение: валюта. Если смешать USD и EUR, замкнутость пропадёт, придётся возвращать `(Money, error)`. Чистая модель достижима тогда, когда валюта закреплена типом или контекстом (кошелёк, счёт), а смешивание ловится на границе.

### 2.2. `Spec[T]`: предикат замкнут на `And` / `Or` / `Not`

```go
type Spec[T any] func(T) bool

func All[T any]() Spec[T] { return func(T) bool { return true } }

func (a Spec[T]) And(b Spec[T]) Spec[T] { return func(x T) bool { return a(x) && b(x) } }
func (a Spec[T]) Or(b Spec[T]) Spec[T]  { return func(x T) bool { return a(x) || b(x) } }
func (a Spec[T]) Not() Spec[T]          { return func(x T) bool { return !a(x) } }

func AllOf[T any](ss ...Spec[T]) Spec[T] {
    r := All[T]()
    for _, s := range ss {
        r = r.And(s)
    }
    return r
}
```

Любая комбинация снова `Spec[User]`, поэтому её можно передать туда же, куда и простое условие. `All` нейтрален для `And`, а значит, пустой `AllOf()` корректен: он ничего не отфильтровывает.