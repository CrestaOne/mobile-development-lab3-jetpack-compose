# Лабораторная работа 3. Начало работы с Jetpack Compose

Дисциплина: «Разработка мобильных приложений»  
Учебное заведение: Кемеровский государственный университет (КемГУ)  
Выполнил: Вовк Глеб Алексеевич, группа ПИз-241  
Год: 2026

## Цель работы

Ознакомиться с базовыми конструкциями фреймворка Jetpack Compose и закрепить
на практике декларативное построение интерфейса. В репозитории собраны
практическое приложение **Happy Birthday** и все четыре контрольных задания
для самопроверки: **Compose Article**, **Task Manager**, **Compose Quadrant**
и **My Information**.

## Средства разработки

- Язык: Kotlin, интерфейс полностью описан с помощью `@Composable`-функций.
- Jetpack Compose BOM `2026.09.00`, Material 3, `activity-compose 1.13.0`,
  `core-ktx 1.19.1`, Compose-компилятор `org.jetbrains.kotlin.plugin.compose`
  версии `2.5.0`.
- Android Gradle Plugin `9.5.3`, Gradle `9.6.0` (в каждом проекте есть Wrapper).
- `compileSdk = 37`, `targetSdk = 34`, `minSdk = 24` (Android 7.0+).
- Сборка проверена на JDK из Android Studio. Все приложения установлены и
  запущены на эмуляторе Android 8.0.0 (API 26), 1080×1920, 420 dpi.

## Состав репозитория

| Папка | Приложение | Раздел задания |
|---|---|---|
| `HappyBirthday/` | Happy Birthday | Практическая часть: текст, `Column`, `Box`, `Image`, `ContentScale`, `alpha`, строковые ресурсы |
| `ComposeArticle/` | Compose Article | Контрольное задание 1: статья о Jetpack Compose |
| `TaskManager/` | Task Manager | Контрольное задание 2: экран выполненного задания |
| `ComposeQuadrant/` | Compose Quadrant | Контрольное задание 3: четыре квадранта с описанием composable-функций |
| `MyInformation/` | My Information | Контрольное задание 4: краткая информация о студенте |
| `docs/screenshots/` | — | Скриншоты всех пяти приложений с эмулятора Android 8.0 |

Каждый каталог — самостоятельный проект Android Studio. Код активности
находится в `app/src/main/java/<package>/MainActivity.kt`, строки — в
`app/src/main/res/values/strings.xml`, тема запуска — в
`app/src/main/res/values/themes.xml`.

## 1. Happy Birthday — практическое приложение

Проект `HappyBirthday` создаёт поздравительную открытку. В
`MainActivity.onCreate()` вызывается `setContent { ... }`; внутри `Surface`
размещён компонент `GreetingImage`.

Строки вынесены в ресурсы:

```xml
<string name="app_name">Happy Birthday</string>
<string name="happy_birthday_text">Happy Birthday Sam!</string>
<string name="signature_text">From Emma</string>
```

`GreetingText(message, from, modifier)` строит вертикальный `Column` с
`Arrangement.Center`, поэтому поздравление и подпись не перекрывают друг друга.
Первый `Text` использует `fontSize = 100.sp`, `lineHeight = 116.sp`,
`textAlign = TextAlign.Center`. Подпись имеет размер `36.sp` и прижата к
правому краю через `Modifier.align(Alignment.End)`.

`GreetingImage` накладывает текст на изображение в контейнере `Box`:

```kotlin
val image = painterResource(R.drawable.androidparty)
Box(modifier = modifier) {
    Image(
        painter = image,
        contentDescription = null,
        contentScale = ContentScale.Crop,
        alpha = 0.5F,
        modifier = Modifier.fillMaxSize()
    )
    GreetingText(
        message = message,
        from = from,
        modifier = Modifier.fillMaxSize().padding(8.dp)
    )
}
```

`ContentScale.Crop` равномерно заполняет экран с обрезкой краёв, `alpha = 0.5F`
делает фон полупрозрачным и повышает контраст текста. Фон
`drawable-nodpi/androidparty.png` взят из официального учебного репозитория
Google (см. `THIRD_PARTY_NOTICES.md`).

<img src="docs/screenshots/HappyBirthday.png" width="300" alt="Happy Birthday: открытка с фоном, поздравлением и подписью From Emma">

## 2. Compose Article — контрольное задание 1

Проект `ComposeArticle` повторяет экран статьи из рисунка 2.36 задания.
`ArticleCard` принимает заголовок, два абзаца и `Painter`. В колонке сверху
вниз расположены:

1. `Image(painter = imagePainter, contentDescription = null)` с шапкой
   `bg_compose_background.png`;
2. заголовок `Jetpack Compose tutorial`, `fontSize = 24.sp`, отступ `16.dp`;
3. короткое описание с отступами по `16.dp` слева и справа и
   `textAlign = TextAlign.Justify`;
4. длинный третий абзац с отступом `16.dp` и выравниванием
   `TextAlign.Justify`.

Все три строки находятся в `strings.xml` под именами
`title_jetpack_compose_tutorial`, `compose_short_desc` и `compose_long_desc`.
Шапка статьи взята из официального репозитория курса.

<img src="docs/screenshots/ComposeArticle.png" width="300" alt="Compose Article: иллюстрированная статья Jetpack Compose tutorial">

## 3. Task Manager — контрольное задание 2

Проект `TaskManager` показывает экран успешного завершения задач. Корневой
`Column` занимает весь экран и центрирует содержимое по вертикали и
горизонтали. Компонент `Image` выводит `ic_task_completed.png`; под ним
расположены два `Text`:

- `All tasks completed` — жирный шрифт (`FontWeight.Bold`), отступы `24.dp`
  сверху и `8.dp` снизу;
- `Nice work!` — размер `16.sp`.

Обе строки вынесены в ресурсы `all_tasks_completed` и `nice_work`. Для
стабильного размера изображения на разных экранах задана ширина `220.dp`.

<img src="docs/screenshots/TaskManager.png" width="300" alt="Task Manager: зелёная галочка, All tasks completed и Nice work!">

## 4. Compose Quadrant — контрольное задание 3

Проект `ComposeQuadrant` делит экран на четыре равных квадранта. Внешний
`Column` содержит два `Row` с весом `1f`; каждый дочерний `ComposableInfoCard`
также занимает равную долю ширины. Внутри карточки:

- `Modifier.fillMaxSize().background(backgroundColor).padding(16.dp)`;
- содержимое центрируется по вертикали и горизонтали;
- название — `FontWeight.Bold`, отступ снизу `16.dp`;
- описание — размер по умолчанию, `TextAlign.Justify`.

| Квадрант | Заголовок | Цвет фона |
|---|---|---|
| Верхний левый | Text composable | `Color(0xFFEADDFF)` |
| Верхний правый | Image composable | `Color(0xFFD0BCFF)` |
| Нижний левый | Row composable | `Color(0xFFB69DF8)` |
| Нижний правый | Column composable | `Color(0xFFF6EDFF)` |

Все восемь строк названий и описаний находятся в `strings.xml`. Цвета
проверены по скриншоту: пиксели фона совпали с заданными значениями.

<img src="docs/screenshots/ComposeQuadrant.png" width="300" alt="Compose Quadrant: четыре цветных квадранта с описаниями composable-функций">

## 5. My Information — контрольное задание 4

Проект `MyInformation` показывает краткую информацию о студенте. Экран
построен по примерному макету с рисунка 2.39:

- вверху по центру — круглая область с иконкой профиля;
- ниже — имя «Вовк Глеб Алексеевич» и жирная подпись «Студент группы ПИз-241»;
- в нижней части — три строки контактов с иконками телефона, социальной сети
  и электронной почты.

Для иконок подключён `androidx.compose.material:material-icons-extended`
(`Icons.Outlined.Person`, `Phone`, `AlternateEmail`, `Email`). Все
отображаемые строки, включая подпись иконки профиля для специальных
возможностей, находятся в `strings.xml`. Поскольку номер телефона и личный
email в задании не указаны, использованы заполнители из образца
`+00 (00) 000 000` и `email@domain.com`; в поле социальной сети указан
публичный GitHub-аккаунт `@CrestaOne`.

<img src="docs/screenshots/MyInformation.png" width="300" alt="My Information: карточка студента с аватаром, именем, группой и контактами">

## Сборка

Требуются Android SDK с платформой 37 и build-tools 36.0.0 и JDK 17 или новее.
Если `JAVA_HOME` и `ANDROID_HOME` уже настроены, из корня репозитория в
Windows:

```powershell
foreach ($project in "HappyBirthday", "TaskManager", "ComposeArticle", "ComposeQuadrant", "MyInformation") {
    Push-Location $project
    .\gradlew.bat assembleDebug --console=plain
    Pop-Location
}
```

В Linux / macOS используется `./gradlew assembleDebug`. Готовый отладочный
APK каждого проекта появляется в
`<Проект>/app/build/outputs/apk/debug/app-debug.apk`. Проекты также
открываются в Android Studio через File → Open.

## Установка и запуск

```powershell
adb install -r HappyBirthday\app\build\outputs\apk\debug\app-debug.apk
adb shell am start -n com.example.happybirthday/.MainActivity

adb install -r ComposeArticle\app\build\outputs\apk\debug\app-debug.apk
adb shell am start -n com.example.composearticle/.MainActivity

adb install -r TaskManager\app\build\outputs\apk\debug\app-debug.apk
adb shell am start -n com.example.taskmanager/.MainActivity

adb install -r ComposeQuadrant\app\build\outputs\apk\debug\app-debug.apk
adb shell am start -n com.example.composequadrant/.MainActivity

adb install -r MyInformation\app\build\outputs\apk\debug\app-debug.apk
adb shell am start -n com.example.myinformation/.MainActivity
```

## Результаты проверки

| Проект | `assembleDebug` | `sdkVersion` / `targetSdk` | Запуск на Android 8.0 |
|---|---|---|---|
| HappyBirthday | BUILD SUCCESSFUL | 24 / 34 | Поздравление и подпись поверх полупрозрачного фона |
| ComposeArticle | BUILD SUCCESSFUL | 24 / 34 | Шапка, заголовок и оба абзаца отображаются |
| TaskManager | BUILD SUCCESSFUL | 24 / 34 | Картинка и обе подписи по центру экрана |
| ComposeQuadrant | BUILD SUCCESSFUL | 24 / 34 | Все четыре цветных квадранта и восемь текстов на месте |
| MyInformation | BUILD SUCCESSFUL | 24 / 34 | Профиль, имя, группа и три контактные строки отображаются |

У всех пяти APK по данным `aapt dump badging`: `sdkVersion:'24'`,
`targetSdkVersion:'34'`, `compileSdkVersion='37'`. Скриншоты в
`docs/screenshots` получены непосредственно с эмулятора после установки
итоговых сборок. Сторонние учебные изображения и их источники перечислены в
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
