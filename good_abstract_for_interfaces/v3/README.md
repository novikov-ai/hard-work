# Выявляем хорошие абстракции для интерфейсов - 3

## Три примера интерфейсов для Обобщения замыкания

### 1. `Transform[T]`

```go
type Transform[T any] func(T) T

func Identity[T any]() Transform[T] { return func(x T) T { return x } } // Null Object

func Chain[T any](ts ...Transform[T]) Transform[T] { // Composite: результат снова Transform[T]
    return func(x T) T {
        for _, t := range ts {
            x = t(x)
        }
        return x
    }
}

normalize := Chain(strings.TrimSpace, strings.ToLower) // функции подходят под тип напрямую
fmt.Println(normalize("  HeLLo ")) // hello
```

Один «метод», вход и выход совпадают, поэтому цепочки строятся без ограничений, а `Identity` нейтрален.

### 2. `Resolver`: Composite «первый непустой результат»

```go
type Resolver interface {
    Resolve(key string) (value string, ok bool)
}

type ResolverFunc func(string) (string, bool)

func (f ResolverFunc) Resolve(k string) (string, bool) { return f(k) }

// Null Object: ничего не находит.
var NoResolver Resolver = ResolverFunc(func(string) (string, bool) { return "", false })

type firstOf []Resolver

func (rs firstOf) Resolve(k string) (string, bool) {
    for _, r := range rs {
        if v, ok := r.Resolve(k); ok {
            return v, true
        }
    }
    return "", false
}

func FirstOf(rs ...Resolver) Resolver { return firstOf(rs) } // Composite

env := ResolverFunc(func(k string) (string, bool) { return os.LookupEnv(k) })
defaults := ResolverFunc(func(k string) (string, bool) { v, ok := map[string]string{"PORT": "8080"}[k]; return v, ok })

cfg := FirstOf(env, defaults, NoResolver)
port, _ := cfg.Resolve("PORT") // из окружения, иначе 8080
```

Это единственный метод (SAM-интерфейс), реализуется функцией, а `FirstOf` сам является `Resolver`, поэтому композиты вкладываются друг в друга.

### 3. `Extract`

```go
type Foo[T1, T2, T3 any] struct {
    F1 T1
    F2 T2
    F3 T3
}

// Берём T1 и игнорируем остальное.
func DoIt[T1, T2, T3 any](foo Foo[T1, T2, T3]) T1 { return foo.F1 }

foo := Foo[int, string, float64]{42, "Hello", 3.14}
fmt.Println(DoIt(foo)) // 42
```

Практический вариант: интерфейс для потребителя, которому нужна только часть данных.

```go
type IDer interface{ ID() string }

func Index[T IDer](items []T) map[string]T {
    m := make(map[string]T, len(items))
    for _, it := range items {
        m[it.ID()] = it
    }
    return m
}
```

`Index` работает с любым типом, у которого есть `ID()`, остальное в нём игнорируется.

## Два примера по Составным типам, включая поддержку перечислимых типов

Когда преобразование `Map(T1) T2` возвращает тип, который сам не компонуется, оборачиваем результат в компонуемый: Composite. Тогда Null Object входа даёт Null Object результата. «Перечислимые типы» здесь — последовательности (`iter.Seq` в Go): Null Object это пустая последовательность, Composite это последовательность из нескольких элементов, поэтому интерфейсы, возвращающие их, как правило, хорошие абстракции.

### 1. `Mapper[T1, T2]` с результатом `Composite[T2]`

```go
type Composite[T any] struct{ Elems []T }

func (c *Composite[T]) Add(v T) { c.Elems = append(c.Elems, v) }

type Mapper[T1, T2 any] interface {
    Map(T1) T2
}

type MapperFunc[T1, T2 any] func(T1) T2

func (f MapperFunc[T1, T2]) Map(x T1) T2 { return f(x) }

// Результат компонуемый: один вход даёт несколько значений.
var variants Mapper[string, Composite[string]] = MapperFunc[string, Composite[string]](
    func(s string) Composite[string] {
        var c Composite[string]
        c.Add(s)
        c.Add(strings.ToUpper(s))
        c.Add(strings.ToLower(s))
        return c
    })

// Null Object: возвращает Null Object результата, то есть пустой Composite.
func NullMapper[T1, T2 any]() Mapper[T1, Composite[T2]] {
    return MapperFunc[T1, Composite[T2]](func(T1) Composite[T2] { return Composite[T2]{} })
}

fmt.Println(variants.Map("Hello").Elems)               // [Hello HELLO hello]
fmt.Println(NullMapper[string, string]().Map("x").Elems) // []
```

Вместо `T2`, у которого нет «пустого» и «объединённого» значения, возвращаем `Composite[T2]`: пустой композит это Null Object, а склейка композитов (`append`) это Composite. Нулевое значение `Composite[T]{}` уже корректный Null Object.

### 2. Результат-последовательность: `iter.Seq`

```go
type Parser[T any] interface {
    Parse(line string) iter.Seq[T]
}

type ParserFunc[T any] func(string) iter.Seq[T]

func (f ParserFunc[T]) Parse(l string) iter.Seq[T] { return f(l) }

// Null Object: пустая последовательность.
func Empty[T any]() iter.Seq[T] { return func(func(T) bool) {} }

// Composite: все парсеры, результаты по очереди.
func AllOf[T any](ps ...Parser[T]) Parser[T] {
    return ParserFunc[T](func(line string) iter.Seq[T] {
        return func(yield func(T) bool) {
            for _, p := range ps {
                for v := range p.Parse(line) {
                    if !yield(v) {
                        return
                    }
                }
            }
        }
    })
}

numbers := ParserFunc[int](func(l string) iter.Seq[int] {
    return func(yield func(int) bool) {
        for _, f := range strings.Fields(l) {
            if n, err := strconv.Atoi(f); err == nil && !yield(n) {
                return
            }
        }
    }
})
lengths := ParserFunc[int](func(l string) iter.Seq[int] {
    return func(yield func(int) bool) { yield(len(l)) }
})

for v := range AllOf(numbers, lengths).Parse("10 abc 20") {
    fmt.Println(v) // 10, 20, 9
}
```

Нет результата это пустая `Seq`, а не `nil` и не ошибка. Ничего не нужно проверять на вызывающей стороне, потребитель просто идёт `for range`. Композит парсеров снова `Parser[T]`. Ленивость позволяет прервать обход, не вычисляя остальное.

## Заключение

Что применимо:

- Функции вида `func(T) T` (опции, middleware, нормализаторы) и единственный метод в интерфейсе с функциональным адаптером (`ResolverFunc`). Уже используются в работе, так что здесь достаточно делать их осознанно: искать нейтральный элемент и вторую реализацию-композит.
- Возвращать последовательность (`iter.Seq` или хотя бы срез) вместо `nil`, `(value, error)` с «не найдено» или специальных значений. Это снимает проверки на `nil` на вызывающей стороне.
- Принимать на входе маленький интерфейс (`IDer`), если нужна только часть данных.