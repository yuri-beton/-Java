## Задание 1. Класс `Profile` (геттеры и сеттеры со строками и флагом)

Создайте класс `Profile` с полями:

- `private String nickname;`
- `private String bio;`
- `private boolean online;`

Сделайте:

- конструктор `public Profile(String nickname)` — задаёт `nickname`, `bio` ставит в `""` (пустую строку), а `online` — в `false`;
- геттеры `getNickname()`, `getBio()` и `isOnline()`;
- `setBio(String bio)` — обновляет `bio`, если передан не `null`;
- `setOnline(boolean online)` — обновляет `online`.

В `main` создайте профиль, обновите статус и описание, выведите данные через геттеры.

## Задание 2. Класс `AppConfig` (статическое поле и статический метод)

Создайте класс `AppConfig` с полями:

- `private static String theme = "light";`
- `private static boolean notificationsEnabled = true;`

Добавьте статические методы:

- `public static String getTheme()` и `public static void setTheme(String theme)` — меняет тему, только если строка не пустая и не `null`;
- `public static boolean isNotificationsEnabled()` и `public static void setNotificationsEnabled(boolean enabled)`.

В `main` измените настройки через имя класса (`AppConfig.setTheme("dark")`) и проверьте их вывод — создавать объект `new AppConfig()` не нужно.

## Задание 3. Класс `Ticket` (общий счётчик номеров через `static`)

Создайте класс `Ticket` с полями:

  

- `private int number;`
- `private String passenger;`
- `private static int nextNumber = 1;`

Сделайте конструктор `public Ticket(String passenger)`:

- записывает `passenger`;
- присваивает текущему билету `number = nextNumber` и увеличивает `nextNumber` на `1`.

Добавьте геттеры `getNumber()` и `getPassenger()`, а также статический метод `public static int getIssuedCount()` — возвращает сколько всего билетов уже выдано (`nextNumber - 1`).

В `main` создайте 3 билета для разных пассажиров и выведите их номера и общее число выданных билетов.

## Задание 4. Найди ошибки и исправь

В коде ниже есть 3 ошибки, связанные с `static`, геттерами/сеттерами и обращением к полям. Найдите их и исправьте:

Java

```java
public class Movie {
    private String title;
    private boolean watched;
    private static int totalMovies = 0;

    public Movie(String title) {
        this.title = title;
        this.watched = false;
        totalMovies++;
    }

    public String getTitle() {
        return title;
    }

    public void setWatched(boolean watched) {
        this.watched = watched;
    }

    public static String getTitleUpper() {
        return title.toUpperCase();
    }

    public static void main(String[] args) {
        Movie m = new Movie("Матрица");
        m.setWatched(true);
        System.out.println(m.isWatched());
    }
}
```

## Задание 5. Мини-практика: класс `Classroom` и `StudentCard`

Создайте два класса в одном файле (основной класс `Classroom` с `main`, а второй класс — без `public`, просто `class StudentCard`):

В `StudentCard`:

- `private String studentName;`
- `private String groupName;`
- `private static int totalCards = 0;`

Сделайте:

- конструктор `public StudentCard(String studentName, String groupName)` — задаёт поля и увеличивает `totalCards` на `1`;
    
- геттеры `getStudentName()` и `getGroupName()`;
    
- `setGroupName(String groupName)` — меняет группу, если строка не `null` и не пустая;
    
- статический метод `public static int getTotalCards()`.
    

В `main` класса `Classroom` создайте пару карточек студентов, переведите одного в другую группу и выведите информацию по карточкам и общее количество карточек.