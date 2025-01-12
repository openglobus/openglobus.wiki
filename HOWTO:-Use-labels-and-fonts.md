# Использование шрифтов в OpenGlobus

## Отображение текстовых меток

Чтобы отобразить текстовую метку на карте в OpenGlobus, необходимо создать векторный слой и добавить в него сущность (`Entity`), в свойствах которой указать параметры `label` и координаты на карте.

### Пример

```javascript
let label = new Entity({
    lonlat: [2.2192664, 46.7237036],
    label: {
        text: "France",
        size: 28,
        outline: 0.17,
        outlineColor: "rgba(0,0,0,0.12)",
        color: "rgba(255,255,255,0.88)",
        align: "center"
    }
});

let towns = new Vector("Towns", {
    entities: [label]	
});

// Или добавление через метод
towns.add(label);

// Или замена всех существующих сущностей новой
towns.setEntities([label]);
```

## Настройка шрифта

По умолчанию метки отображаются со шрифтом Arial, если в свойстве label не указано поле face. Чтобы использовать другой шрифт, задайте его название, например:

```javascript
let label = new Entity({
    lonlat: [2.2192664, 46.7237036],
    label: {
        text: "France",
        size: 28,
        face: "Karla-Medium",
        outline: 0.17,
        outlineColor: "rgba(0,0,0,0.12)",
        color: "rgba(255,255,255,0.88)",
        align: "center"
    }
});
```

Чтобы шрифт заработал, необходимо указать путь к файлам шрифтов через параметр fontsSrc в настройках Globe:

```javascript
let globe = new Globe({
    ...
    fontsSrc: "./fonts",
});
```

Пример использования с указанным шрифтом:

(https://sandbox.openglobus.org/examples/moon/moon.html)(https://sandbox.openglobus.org/examples/moon/moon.html).

В этом примере шрифт находится по пути: https://sandbox.openglobus.org/examples/moon/fonts/.

## Как устроен шрифт в OpenGlobus

Шрифт в OpenGlobus состоит из двух основных файлов:

* JSON-файл: содержит описание свойств шрифта (смещения, текстурные координаты символов).
* PNG-файл: текстурный атлас символов.

Пример атласа текстуры:

![image](https://github.com/user-attachments/assets/1086555d-c9b5-47dd-95b7-b382985d3e29)

Для более глубокого понимания технологии можно ознакомиться с [этой статьей](https://levelup.gitconnected.com/msdf-font-rendering-in-webgl-91ce192d2bec).

## Создание шрифтов для OpenGlobus

Выберите интересующий вас шрифт в формате TTF, например, на [Google Fonts](https://fonts.google.com/), и скачайте его.
Файл с символами (латинский алфавит и специальные символы) уже доступен в репозитории OpenGlobus — [charset.txt](https://github.com/openglobus/openglobus/blob/master/bmfont/charset.txt). Если вам нужен другой набор символов, создайте свой файл.
Сгенерируйте шрифт с помощью утилиты [msdf-bmfont-xml](https://github.com/soimy/msdf-bmfont-xml).

## Генерация шрифта

В репозитории OpenGlobus в папке **/bmfont** есть скрипты для Windows (bmfont.cmd) и Linux (bmfont.sh).

Пример команды для генерации:

```
.\bmfont.cmd .\Karla-Medium.ttf .\temp
```

После выполнения в указанной папке `temp ` появятся файлы:

* **Karla-Medium.png** — текстурный атлас символов,
* **Karla-Medium.json** — описание шрифта.

Переместите их в папку с вашими шрифтами и укажите путь в параметре `fontsSrc` при инициализации `Globe`.

## Пример с добавлением шрифта

let globe = new Globe({
    ...
    fontsSrc: "./fonts",
});

```javascript
let label = new Entity({
    lonlat: [2.2192664, 46.7237036],
    label: {
        text: "France",
        size: 28,
        face: "Karla-Medium",
        outline: 0.17,
        outlineColor: "rgba(0,0,0,0.12)",
        color: "rgba(255,255,255,0.88)",
        align: "center"
    }
});
```

После этого метка на карте будет отображаться с указанным шрифтом. Аналогично можно добавлять другие шрифты, как в [примере с Луной](https://sandbox.openglobus.org/examples/moon/moon.html).

Использование шрифтов без карты
Шрифты OpenGlobus можно использовать и без карты. Пример:
[https://sandbox.openglobus.org/examples/fonts](https://sandbox.openglobus.org/examples/fonts).
