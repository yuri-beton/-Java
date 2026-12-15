**Геттеры и сеттеры** — это обычные методы для безопасного чтения и изменения `private`-полей объекта, а ключевое слово **`static`** помечает поля и методы, которые принадлежат самому классу целиком, а не каждому отдельному объекту.

## Геттеры и сеттеры

Когда поля класса закрыты через `private`, внешний код не может напрямую прочитать или изменить их. Для работы с такими полями используют соглашение:

- **Геттер (`get...` или `is...` для `boolean`)** — возвращает значение поля.
- **Сеттер (`set...`)** — записывает новое значение в поле, обычно с проверкой корректности.

Java

```java
public class Person {
    private String name;
    private int age;
    private boolean active;

    public Person(String name, int age) {
        this.name = name;
        setAge(age); // используем сеттер, чтобы сразу применить проверку
        this.active = true;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        if (name != null && !name.isBlank()) {
            this.name = name;
        }
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        if (age >= 0 && age <= 150) {
            this.age = age;
        }
    }

    public boolean isActive() {
        return active;
    }
}
```

- Для полей типа `boolean` в Java часто пишут `is...()` вместо `get...()` (например, `isActive()`).
- Не каждому полю нужен сеттер: если значение задаётся один раз в конструкторе и менять его нельзя, оставляют только геттер.

## Ключевое слово `static`

Обычные поля и методы принадлежат **конкретному объекту** (экземпляру). Поля и методы с модификатором **`static`** принадлежат **самому классу** — существует только одна копия статического поля на весь класс, независимо от того, сколько создано объектов.

Java

```java
public class Counter {
    private int value;          // у каждого объекта свой счётчик
    private static int totalCreated = 0; // один общий счётчик на весь класс

    public Counter() {
        this.value = 0;
        totalCreated++;
    }

    public void increment() {
        value++;
    }

    public int getValue() {
        return value;
    }

    public static int getTotalCreated() {
        return totalCreated;
    }
}
```

### Важные правила для `static`

- **Обращение через имя класса:** вызывать статический метод или обращаться к статическому полю правильно через имя класса — `Counter.getTotalCreated()`, а не через объект (хотя синтаксически Java разрешает и через объект, так делают редко, чтобы не путать читателей).
- **Внутри `static`-метода нет `this`:** статический метод не привязан ни к какому конкретному объекту, поэтому он не может напрямую обращаться к обычным (нестатическим) полям и методам без ссылки на объект.
- **Метод `main` — тоже `static`:** Java запускает `public static void main(String[] args)` ещё до того, как создан какой-либо объект вашего класса. Поэтому внутри `main` для работы с обычными полями и методами сначала создают объект через `new`.

## Как это работает вместе

Java

```java
public class Main {
    public static void main(String[] args) {
        Counter c1 = new Counter();
        Counter c2 = new Counter();

        c1.increment();
        c1.increment();

        System.out.println(c1.getValue());            // 2 (своё поле объекта c1)
        System.out.println(c2.getValue());            // 0 (своё поле объекта c2)
        System.out.println(Counter.getTotalCreated()); // 2 (общее поле класса)
    }
}
```

## Короткая шпаргалка

|**Понятие**|**Суть**|**Главный нюанс**|
|---|---|---|
|**Геттер**|Возвращает значение `private`-поля|Для `boolean` часто называется `is...()`|
|**Сеттер**|Обновляет значение `private`-поля|Удобное место для валидации данных|
|**`static`-поле**|Общее для всех объектов класса|Хранится в одном экземпляре на класс|
|**`static`-метод**|Метод уровня класса, без `this`|Не видит обычные поля и методы без объекта|