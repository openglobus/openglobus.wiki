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

