useCaseDiagram
    actor "Пользователь" as User

    package "Система мониторинга тритонов" {
        
        usecase "Опознать тритона" as UC1
        usecase "Управлять проектами" as UC2
        usecase "Создать новую карту" as UC3

        -- Детали для Опознания --
        usecase "Загрузить фото" as UC1_Load
        usecase "Фильтровать (вид/территория)" as UC1_Filter
        usecase "Переименовать файл" as UC1_Rename
        usecase "Обработка и сравнение с БД" as UC1_Process
        usecase "Зарегистрировать нового тритона" as UC1_New

        -- Детали для Проектов --
        usecase "Поиск и фильтрация" as UC2_Search
        usecase "Просмотр карточки" as UC2_Card
        usecase "Редактировать данные" as UC2_Edit
        usecase "Просмотр истории" as UC2_History
        usecase "Удалить карту" as UC2_Delete

        -- Детали для Новой карты --
        usecase "Выбрать тип карты (ИК/КВ)" as UC3_Type
        usecase "Заполнить анкету" as UC3_Form
        usecase "Сохранить результат" as UC3_Save
    }

    %% Связи Актера
    User --> UC1
    User --> UC2
    User --> UC3

    %% Связи для Опознания
    UC1 ..> UC1_Load : <<include>>
    UC1 ..> UC1_Process : <<include>>
    UC1 ..> UC1_Filter : <<extend>>
    UC1 ..> UC1_Rename : <<extend>>
    UC1_Process ..> UC1_New : <<extend>> (если не найдено)

    %% Связи для Проектов
    UC2 ..> UC2_Search : <<include>>
    UC2 ..> UC2_Card : <<include>>
    UC2_Card ..> UC2_Edit : <<extend>>
    UC2_Card ..> UC2_History : <<extend>>
    UC2_Card ..> UC2_Delete : <<extend>>

    %% Связи для Новой карты
    UC3 ..> UC1_Load : <<include>> (повторное использование)
    UC3 ..> UC3_Type : <<include>>
    UC3 ..> UC3_Form : <<include>>
    UC3 ..> UC3_Save : <<include>>
