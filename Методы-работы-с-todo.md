# Методы работы с todo 

`/api/v1/todo_list/`

- [Создание проекта](#Создание-проекта)
- [Получение списка проектов](#Получение-списка-проектов)
- [Изменение названия проекта](#Изменение-названия-проекта)
- [Удаление проекта](#Удаление-проекта)
- [Создание Todo](#Создание-Todo)
- [Получение todo](#Получение-todo)
- [Изменить todo](#Изменить-todo)
- [Удалить todo](#Удалить-todo)

## Создание проекта

### Запрос

    POST projects
    
| Заголовок | Значение | Обязательный | Тип |
| :---: | :---: | :---: | :---: |
| Authorization | Bearer `<token>` | да | string |

| Параметры | Обязательный | Тип |
| :---: | :---: | :---: |
| project_name	| да |	string |

- Project name должно быть от 2 до 120 символов включительно. 
- Поле может содержать следующие символы: `0-9 a-z A-z а-я А-Я ё Ё ! , ? " - _ ' `
- Название проекта должно быть уникальным в рамках одного пользовательского профиля

### Ответ

status code 200

``` 
{
    "data": {
        "project_id": "60e5cd8cf62d970f1e0d5873"
    },
    "errors": null,
    "status": 200
}
```

#### Ошибки

status code 400

Ошибки валидации, обязательных полей, дублирующего названия проекта

``` 
{
    "data": null,
    "errors": [
        {
            "error": "Не заполнено обязательное поле."
        }
    ],
    "status": 400
}
```

## Получение списка проектов

### Запрос

    GET projects
  
| Заголовок | Значение | Обязательный | Тип |
| :---: | :---: | :---: | :---: |
| Authorization | Bearer `<token>` | да | string | 

### Ответ

status code 200

``` 
{
    "data": [
        {
            "_id": "60e5cd8cf62d970f1e0d5873",
            "project_name": "Первый тестовый проект test_admin_todo"
        }
    ]
}    
```

## Изменение названия проекта

### Запрос

    PUT projects/<project_id>
    
| Заголовок | Значение | Обязательный | Тип |
| :---: | :---: | :---: | :---: |
| Authorization | Bearer `<token>` | да | string | 

| Параметры | Обязательный | Тип |
| :---: | :---: | :---: |
| project_name	| да |	string |

### Ответ

status code 200

``` 
{
    "data": {
        "n": 1,
        "nModified": 1,
        "ok": 1.0,
        "updatedExisting": true
    },
    "errors": null
}
```

#### Ошибки

status code 400

Проверка на обязательное поле

``` 
{
    "data": {
        "n": 1,
        "nModified": 1,
        "ok": 1.0,
        "updatedExisting": true
    },
    "errors": [
        {
            "message": "укажите имя проекта"
        }
    ]
}
```
На данный момент в этот метод не встроена валидация поля проекта

## Удаление проекта
    
### Запрос

    DELETE projects/<project_id>
    
| Заголовок | Значение | Обязательный | Тип |
| :---: | :---: | :---: | :---: |
| Authorization | Bearer `<token>` | да | string | 

### Ответ

status code 200

``` 
{
    "data": [
        {
            "acknowledged": true,
            "deletedCount": 1
        }
    ]
}
```

## Создание Todo

### Запрос

    POST todo
    
| Заголовок | Значение | Обязательный | Тип |
| :---: | :---: | :---: | :---: |
| Authorization | Bearer `<token>` | да | string | 

| Параметры | Обязательный | Тип |
| :---: | :---: | :---: |
| description	| да |	string |
| project_id | нет | string |
| date | нет | date iso format |
| mark_id  | нет | string |
| user_id | нет | string |

description - уникальное название, длиной от 1 до 1000 символов.

mark_id можно добавлять несколько меток. 
ID метки отображается в списке в методе взаимодействия с профилем

user_id для будущей возможности совместного доступа к id

### Ответ

status code 200

``` 
{
    "data": {
        "todo_id": "60e5d41df62d970f1e0d5874"
    },
    "errors": null,
    "status": 200
}
```

#### Ошибки

status code 400

Дублирующиеся название todo, отсутствие обязательного поля. Пример,

``` 
{
    "data": null,
    "errors": [
        {
            "description_error": "Такое название задачи уже существует"
        }
    ],
    "status": 400
}
```

## Получение todo

### Запрос

    GET todo
    
| Заголовок | Значение | Обязательный | Тип |
| :---: | :---: | :---: | :---: |
| Authorization | Bearer `<token>` | да | string |

### Ответ

status code 200

``` 
{
    "data": [
        {
            "_id": "60e5d41df62d970f1e0d5874",
            "author_id": "60e5a608f62d970f1e0d5870",
            "date": null,
            "description": "Туду без проекта без маркеров",
            "list_id_marks": [],
            "project_id": null
        },
        {
            "_id": "60e5d4e7f62d970f1e0d5875",
            "author_id": "60e5a608f62d970f1e0d5870",
            "date": "2021-01-04 11:00:00",
            "description": "Туду без проекта без маркеров111",
            "list_id_marks": [
                "605873c2bcc883d9b21d2710",
                "605873d5bcc883d9b21d2711"
            ],
            "project_id": "60584c5e4f566d7308dae673"
        }
    ]
}
```

## Изменить todo

### Запрос

    PUT todo/<todo_id>

| Заголовок | Значение | Обязательный | Тип |
| :---: | :---: | :---: | :---: |
| Authorization | Bearer `<token>` | да | string |

| Параметры | Обязательный | Тип |
| :---: | :---: | :---: |
| description	| да |	string |

*на данный момент метод находится на доработке

### Ответ

status code 200

``` 
{
    "data": {
        "n": 1,
        "nModified": 1,
        "ok": 1.0,
        "updatedExisting": true
    },
    "errors": null,
    "status": 200
}
```

## Удалить todo
Метод переписывается, изменится структура ответа
### Запрос

    DELETE todo/<todo_id>
    
| Заголовок | Значение | Обязательный | Тип |
| :---: | :---: | :---: | :---: |
| Authorization | Bearer `<token>` | да | string |

### Ответ
status code 200

``` 
{
    "n": 1,
    "nModified": 1,
    "ok": 1.0,
    "updatedExisting": true
}
```