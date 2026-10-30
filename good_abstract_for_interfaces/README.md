# Выявляем хорошие абстракции для интерфейсов - 1

## 1. Хороший: `io.Writer` (stdlib, используется везде, в т.ч. в логгерах `slog`/`zap`/`logrus`)

```go
type Writer interface {
    Write(p []byte) (n int, err error)
}
```

Одна сигнатура, и все три паттерна уже есть в stdlib:

| Паттерн | Реализация |
|---|---|
| Null Object | `io.Discard` |
| Composite | `io.MultiWriter(w1, w2, ...)` |
| Decorator | `bufio.Writer`, `gzip.Writer`, `io.TeeReader` (для Reader) |

Типичный прод-кейс: писать логи одновременно в stdout и в файл с ротацией, а в тестах молчать.

```go
var w io.Writer = io.MultiWriter(os.Stdout, rotatingFile) // Composite
if testing {
    w = io.Discard // Null Object
}
logger := slog.New(slog.NewJSONHandler(w, nil))
```

**Почему хорош:** одна сигнатура, ошибка встроена в результат, `io.MultiWriter` сам выбирает политику (остановиться на первой ошибке), и интерфейс не нужно менять.

---

## 2. Хороший: `http.RoundTripper` (stdlib, на нём построены `otelhttp`, retry-клиенты, `oauth2.Transport`)

```go
type RoundTripper interface {
    RoundTrip(*http.Request) (*http.Response, error)
}
```

Это классический способ реализовать cross-cutting concerns (трассировка, метрики, ретраи, авторизация) декораторами:

```go
type RoundTripperFunc func(*http.Request) (*http.Response, error)

func (f RoundTripperFunc) RoundTrip(r *http.Request) (*http.Response, error) { return f(r) }

type Middleware func(http.RoundTripper) http.RoundTripper // замкнуто: T -> T

func Chain(rt http.RoundTripper, ms ...Middleware) http.RoundTripper {
    for i := len(ms) - 1; i >= 0; i-- {
        rt = ms[i](rt)
    }
    return rt
}

client := &http.Client{
    Transport: Chain(http.DefaultTransport,
        otelhttp.NewTransport, // трассировка (реальная библиотека)
        WithRetry(3),
        WithAuth(tokenSource),
        WithMetrics(registry),
    ),
}
```

- Null Object: `Middleware`, который возвращает `rt` без изменений.
- Composite: `Chain`.
- Тип `func(RoundTripper) RoundTripper` замкнут (Closure of Operations), поэтому композиция работает как арифметика.

**Почему хорош:** одна сигнатура, входные и выходные типы совпадают на уровне middleware, поэтому доступна вся композиция.

---

## 3. Плохой: `s3iface.S3API` (AWS SDK for Go v1)

```go
type S3API interface {
    AbortMultipartUpload(...)
    CopyObject(...)
    CreateBucket(...)
    DeleteObject(...)
    GetObject(...)
    ListObjectsV2(...)
    PutObject(...)
    // ... ещё сотни методов, и для каждого есть *WithContext и *Request-варианты
}
```

Этим интерфейсом пользовались в проде, чтобы подменять S3 моками в тестах:

```go
type Uploader struct {
    s3 s3iface.S3API // зависим от сотен методов, а используем один
}

func (u *Uploader) Upload(...) { u.s3.PutObject(...) }
```

Что не получается:

- **Null Object**: непонятно, что должны возвращать сотни методов, поэтому приходится встраивать `s3iface.S3API` в заглушку и надеяться, что ненужные методы не вызовут (иначе паника на `nil`).
- **Composite**: что значит «композит из двух S3»? `ListBuckets` объединяет списки, `GetObject` берёт первый успех, `DeleteObject` удаляет везде? Единой политики нет.
- **Decorator**: чтобы добавить, например, ретраи только на `PutObject`, нужно обернуть весь интерфейс.
- Любое добавление в SDK ломает все ручные реализации.

AWS SDK v2 отказался от этого подхода и рекомендует **определять маленький интерфейс на стороне потребителя**:

```go
type objectPutter interface {
    PutObject(ctx context.Context, in *s3.PutObjectInput, opts ...func(*s3.Options)) (*s3.PutObjectOutput, error)
}
```

Теперь Null Object, Decorator (ретраи, метрики) и мок тривиальны, а Composite хотя бы осмыслен (например, запись в два бакета).

**Вывод:** размер интерфейса напрямую определяет возможность композиции. ISP здесь не «красота», а условие, при котором вообще можно построить Composite.

---

## Итог

| Интерфейс | Null Object | Composite | Decorator | Оценка |
|---|---|---|---|---|
| `io.Writer` | `io.Discard` | `io.MultiWriter` | `bufio`, `gzip` | хороший |
| `http.RoundTripper` | identity middleware | `Chain` | retry, tracing, auth | хороший |
| `s3iface.S3API` | непонятно | неоднозначно | громоздко | плохой |
