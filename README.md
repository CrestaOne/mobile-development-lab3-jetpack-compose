# Лабораторная работа 3. Начало работы с Jetpack Compose

Дисциплина: «Разработка мобильных приложений»  
Учебное заведение: Кемеровский государственный университет (КемГУ)  
Выполнил: Вовк Глеб Алексеевич, группа ПИз-241  
Год: 2026

## Цель работы

Ознакомиться с базовыми конструкциями фреймворка Jetpack Compose и закрепить
на практике декларативное построение интерфейса. В репозитории собраны
практическое приложение **«С днём рождения!»** и все четыре контрольных задания
для самопроверки: **«Статья о Compose»**, **«Менеджер задач»**,
**«Квадранты Compose»** и **«Обо мне»**. Все отображаемые строки локализованы
на русский язык; имена проектов и пакетов сохранены по заданию.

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
| `HappyBirthday/` | С днём рождения! | Практическая часть: текст, `Column`, `Box`, `Image`, `ContentScale`, `alpha`, строковые ресурсы |
| `ComposeArticle/` | Статья о Compose | Контрольное задание 1: статья о Jetpack Compose |
| `TaskManager/` | Менеджер задач | Контрольное задание 2: экран выполненного задания |
| `ComposeQuadrant/` | Квадранты Compose | Контрольное задание 3: четыре квадранта с описанием composable-функций |
| `MyInformation/` | Обо мне | Контрольное задание 4: краткая информация о студенте |
| `docs/screenshots/` | — | Скриншоты всех пяти приложений с эмулятора Android 8.0 |

Каждый каталог — самостоятельный проект Android Studio. Код активности
находится в `app/src/main/java/<package>/MainActivity.kt`, строки — в
`app/src/main/res/values/strings.xml`, тема запуска — в
`app/src/main/res/values/themes.xml`.

## 1. «С днём рождения!» (проект `HappyBirthday`) — практическое приложение

Проект `HappyBirthday` создаёт поздравительную открытку. В
`MainActivity.onCreate()` вызывается `setContent { ... }`; внутри `Surface`
размещён компонент `GreetingImage`.

Строки вынесены в ресурсы:

```xml
<string name="app_name">С днём рождения!</string>
<string name="happy_birthday_text">С днём рождения, Сэм!</string>
<string name="signature_text">От Эммы</string>
```

`GreetingText(message, from, modifier)` строит вертикальный `Column` с
`Arrangement.Center`, поэтому поздравление и подпись не перекрывают друг друга.
Первый `Text` использует `fontSize = 72.sp`, `lineHeight = 88.sp`,
`textAlign = TextAlign.Center`. Размер подобран для русского поздравления:
исходные `100.sp` не помещались в ширину экрана и разрывали слово «рождения»
посередине; `72.sp` позволяют вывести всё слово целиком. Подпись имеет размер `36.sp` и прижата к правому краю через
`Modifier.align(Alignment.End)`.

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

<img src="docs/screenshots/HappyBirthday.png" width="300" alt="С днём рождения!: открытка с полупрозрачным фоном, русским поздравлением и подписью «От Эммы»">

## 2. «Статья о Compose» (проект `ComposeArticle`) — контрольное задание 1

Проект `ComposeArticle` повторяет экран статьи из рисунка 2.36 задания.
`ArticleCard` принимает заголовок, два абзаца и `Painter`. В колонке сверху
вниз расположены:

1. `Image(painter = imagePainter, contentDescription = null)` с шапкой
   `bg_compose_background.png`;
2. заголовок «Руководство по Jetpack Compose», `fontSize = 24.sp`, отступ `16.dp`;
3. короткое описание с отступами по `16.dp` слева и справа и
   `textAlign = TextAlign.Justify`;
4. длинный третий абзац с отступом `16.dp` и выравниванием
   `TextAlign.Justify`.

Для русского текста обоим абзацам заданы `fontSize = 14.sp` и
`lineHeight = 20.sp`: так более длинные русские фразы целиком помещаются на
экране и не обрезаются снизу.

Все три строки находятся в `strings.xml` под именами
`title_jetpack_compose_tutorial`, `compose_short_desc` и `compose_long_desc`.
Шапка статьи взята из официального репозитория курса.

<img src="docs/screenshots/ComposeArticle.png" width="300" alt="Статья о Compose: иллюстрированная статья «Руководство по Jetpack Compose»">

## 3. «Менеджер задач» (проект `TaskManager`) — контрольное задание 2

Проект `TaskManager` показывает экран успешного завершения задач. Корневой
`Column` занимает весь экран и центрирует содержимое по вертикали и
горизонтали. Компонент `Image` выводит `ic_task_completed.png`; под ним
расположены два `Text`:

- «Все задачи выполнены» — жирный шрифт (`FontWeight.Bold`), отступы `24.dp`
  сверху и `8.dp` снизу;
- «Отличная работа!» — размер `16.sp`.

Обе строки вынесены в ресурсы `all_tasks_completed` и `nice_work`. Для
стабильного размера изображения на разных экранах задана ширина `220.dp`.

<img src="docs/screenshots/TaskManager.png" width="300" alt="Менеджер задач: зелёная галочка, надписи «Все задачи выполнены» и «Отличная работа!»">

## 4. «Квадранты Compose» (проект `ComposeQuadrant`) — контрольное задание 3

Проект `ComposeQuadrant` делит экран на четыре равных квадранта. Внешний
`Column` содержит два `Row` с весом `1f`; каждый дочерний `ComposableInfoCard`
также занимает равную долю ширины. Внутри карточки:

- `Modifier.fillMaxSize().background(backgroundColor).padding(16.dp)`;
- содержимое центрируется по вертикали и горизонтали;
- название — `FontWeight.Bold`, отступ снизу `16.dp`;
- описание — размер по умолчанию, `TextAlign.Justify`.

| Квадрант | Заголовок | Цвет фона |
|---|---|---|
| Верхний левый | Текстовый компонент | `Color(0xFFEADDFF)` |
| Верхний правый | Компонент изображения | `Color(0xFFD0BCFF)` |
| Нижний левый | Горизонтальный ряд | `Color(0xFFB69DF8)` |
| Нижний правый | Вертикальный столбец | `Color(0xFFF6EDFF)` |

Все восемь строк названий и описаний находятся в `strings.xml`. Цвета
проверены по скриншоту: пиксели фона совпали с заданными значениями.

<img src="docs/screenshots/ComposeQuadrant.png" width="300" alt="Квадранты Compose: четыре цветных квадранта с русскими описаниями composable-функций">

## 5. «Обо мне» (проект `MyInformation`) — контрольное задание 4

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

<img src="docs/screenshots/MyInformation.png" width="300" alt="Обо мне: карточка студента с аватаром, именем, группой и контактами">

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
открываются в Android Studio через «Файл → Открыть».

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
| `HappyBirthday` — «С днём рождения!» | BUILD SUCCESSFUL | 24 / 34 | Русское поздравление и подпись поверх полупрозрачного фона |
| `ComposeArticle` — «Статья о Compose» | BUILD SUCCESSFUL | 24 / 34 | Шапка, русский заголовок и оба абзаца отображаются |
| `TaskManager` — «Менеджер задач» | BUILD SUCCESSFUL | 24 / 34 | Картинка и обе русские подписи по центру экрана |
| `ComposeQuadrant` — «Квадранты Compose» | BUILD SUCCESSFUL | 24 / 34 | Все четыре цветных квадранта и восемь русских текстов на месте |
| `MyInformation` — «Обо мне» | BUILD SUCCESSFUL | 24 / 34 | Профиль, имя, группа и три контактные строки отображаются |

У всех пяти APK по данным `aapt dump badging`: `sdkVersion:'24'`,
`targetSdkVersion:'34'`, `compileSdkVersion='37'`. Скриншоты в
`docs/screenshots` получены непосредственно с эмулятора после установки
итоговых сборок. Сторонние учебные изображения и их источники перечислены в
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
