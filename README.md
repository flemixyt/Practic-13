<img width="1717" height="862" alt="image" src="https://github.com/user-attachments/assets/439b1287-c07c-49fb-be28-b545c556bed5" />---
Title: "Практическая работа №13: Введение в систему виджетов Flutter"
Discipline: "Разработка мобильных приложений"
Tags: [flutter, widgets, stateless, stateful, lifecycle, build-context, keys, scaffold]
---

# 📋 ПРАКТИЧЕСКАЯ РАБОТА №13 @flemixyt: "Введение в виджеты во Flutter (Архитектура трех деревьев, Жизненный цикл, BuildContext, Keys)"

> [!NOTE]
> **Цель работы:** Досконально изучить фундаментальную концепцию «Всё есть виджет» во Flutter. Разобрать устройство трех деревьев (Widget, Element, RenderObject), освоить различия между `StatelessWidget` и `StatefulWidget`, детально исследовать фазы жизненного цикла `State`, изучить механизм поиска зависимостей через `BuildContext`, научиться управлять состоянием списков с помощью ключей (`Keys`) и проектировать экраны на базе `Scaffold`.

---

## 📋 Содержание

1. [Философия Flutter: Архитектура трех параллельных деревьев](#1-философия-flutter-архитектура-трех-параллельных-деревьев)
2. [Тема 1. StatelessWidget: декларативная неизменяемость и декомпозиция](#тема-1-statelesswidget-декларативная-неизменяемость-и-декомпозиция)
3. [Тема 2. StatefulWidget и исчерпывающий жизненный цикл State](#тема-2-statefulwidget-и-исчерпывающий-жизненный-цикл-state)
4. [Тема 3. BuildContext: навигация по дереву и поиск предков](#тема-3-buildcontext-навигация-по-дереву-и-поиск-предков)
5. [Тема 4. Ключи (Keys): сохранение состояния в динамических структурах](#тема-4-ключи-keys-сохранение-состояния-в-динамических-структурах)
6. [Тема 5. Базовый анатомический каркас: MaterialApp и Scaffold](#тема-5-базовый-анатомический-каркас-materialapp-и-scaffold)
7. [50 Смешанных заданий по системе виджетов (Widget Mastery)](#50-смешанных-заданий-по-системе-виджетов)

---
## 50 Смешанных заданий по системе виджетов

Задания охватывают ключевые сценарии конструирования интерактивных экранов, декомпозиции и управления жизненным циклом.

### Блок 1: StatelessWidget, декомпозиция и чистый UI (1–10)

1. **Визитка специалиста:** Создайте модульный `StatelessWidget` карточки с аватаром, именем, бейджем должности и кнопкой связи.
<img width="1717" height="652" alt="image" src="https://github.com/user-attachments/assets/b59cd4c2-8718-4e0d-ba69-0d63926347a8" />

2. **Плитка характеристик товара:** Сверстайте виджет, отображающий иконку параметра, название характеристики и ее значение.
<img width="1716" height="855" alt="image" src="https://github.com/user-attachments/assets/fd5a073b-d5fb-4f26-b293-517bdfdc598f" />

3. **Рейтинг звездами:** Напишите виджет, принимающий число `double rating = 4.5` и рисующий 5 звезд (закрашенные, наполовину закрашенные и пустые).
<img width="1716" height="855" alt="image" src="https://github.com/user-attachments/assets/b9c20992-663f-4be6-8256-d9f08b36990d" />

4. **Бейдж статуса заказа:** Создайте виджет, принимающий перечисление `OrderStatus` и меняющий цвет плашки (зеленый, желтый, красный).
<img width="1720" height="862" alt="image" src="https://github.com/user-attachments/assets/d5a6db65-2e96-416a-8957-ec9314284187" />

5. **Индикатор прогресса с процентами:** Сверстайте горизонтальную полосу прогресса с текстовым процентом внутри полосы.
<img width="1715" height="863" alt="image" src="https://github.com/user-attachments/assets/3ff8f85b-979d-46f6-997f-115701ab78a7" />

6. **Цитата с декоративной линией:** Виджет отображения цитаты с цветной вертикальной полосой слева и курсивным текстом.
<img width="1718" height="855" alt="image" src="https://github.com/user-attachments/assets/1b68b729-32fb-4aa1-a6bd-7c6fc8d14a51" />

7. **Карточка баланса карты:** Сверстайте виджет банковской карты с градиентным фоном и маскированным номером счета.
<img width="1719" height="857" alt="image" src="https://github.com/user-attachments/assets/42648db7-9469-4b28-8a21-2adfdf08acde" />

8. **Элемент списка настроек с переключателем:** Создайте переиспользуемый виджет с иконкой, заголовком и виджетом действия справа.
<img width="1720" height="858" alt="image" src="https://github.com/user-attachments/assets/8b9a7c23-d57f-48aa-aff7-1c241d97d39a" />

9. **Тег категории со счетчиком:** Сверстайте кликабельный овал с названием категории и серым кружком с числом товаров.
<img width="1720" height="858" alt="image" src="https://github.com/user-attachments/assets/4ab47c1f-03ef-45f2-bf87-316fa6b261a1" />

10. **Экран пустой выдачи (Empty State):** Сделайте виджет с иллюстрацией, заголовком «Ничего не найдено» и кнопкой сброса фильтра.
<img width="1720" height="858" alt="image" src="https://github.com/user-attachments/assets/13ca43d6-acbf-4e9b-be2e-8dfe5613dddc" />

### Блок 2: StatefulWidget и тонкости жизненного цикла (11–20)

11. **Интерактивная кнопка-лайк:** Создайте виджет сердечка, меняющий цвет с серого на красный и анимирующий масштаб при клике.
<img width="1717" height="858" alt="image" src="https://github.com/user-attachments/assets/05341d59-2065-488e-9631-06996b20720e" />
<img width="1715" height="863" alt="image" src="https://github.com/user-attachments/assets/d7554cab-b1d0-478d-955b-a50e14ebe832" />

12. **Секундомер тренировки:** Разработайте экран с кнопками «Старт», «Пауза», «Сброс» с полным контролем таймера в `dispose()`.
<img width="1718" height="859" alt="image" src="https://github.com/user-attachments/assets/d30548c3-f3b9-4ccc-9f07-c28ca2257cab" />

13. **Аккордеон (Сворачиваемый блок):** Создайте виджет с заголовком, по тапу на который плавно раскрывается блок скрытого текста.
<img width="1716" height="858" alt="image" src="https://github.com/user-attachments/assets/9f83bf2f-7e9e-4eae-891a-032b8a0b7e65" />

14. **Поле ввода с маской телефона:** Реализуйте форматирование ввода телефонного номера на базе слушателя `TextEditingController`.
<img width="1718" height="859" alt="image" src="https://github.com/user-attachments/assets/3d4262e9-a45f-425c-bd8a-c5256fb0391f" />

15. **Детектор сворачивания экрана:** Реализуйте подписку на системный жизненный цикл приложения через миксин `WidgetsBindingObserver`.
<img width="1719" height="856" alt="image" src="https://github.com/user-attachments/assets/d90df842-b14c-467c-8882-1ec4150341da" />

16. **Счетчик символов в реальном времени:** Поле ввода отзыва, под которым отображается счетчик оставшихся знаков (например, «Осталось 140 из 200»).
<img width="1723" height="858" alt="image" src="https://github.com/user-attachments/assets/efb433da-5be8-4a21-b456-25a04b785419" />

17. **Динамический переключатель вкладок (Custom Tab):** Сделайте свой переключатель из 3 кнопок без использования готового `TabBar`.
<img width="1717" height="860" alt="image" src="https://github.com/user-attachments/assets/1219ecfe-1d70-41f1-bca7-4c40515f8133" />

18. **Интерактивный ползунок громкости:** Создайте виджет со слайдером, меняющим иконку динамика (без звука, тихо, громко) в зависимости от значения.
<img width="1717" height="856" alt="image" src="https://github.com/user-attachments/assets/96126bf3-f95e-419d-8dfa-300d7672d5fc" />

19. **Переключатель видимости пароля:** Поле ввода пароля с иконкой глаза, переключающей режим скрытия символов `obscureText`.
<img width="1721" height="859" alt="image" src="https://github.com/user-attachments/assets/cd18f809-4edf-4505-b455-0f3b29b10412" />

20. **Автоматический переход фокуса:** Сверстайте 4 поля для ввода SMS-кода, автоматически переключающие фокус на следующее поле по мере ввода.
<img width="1716" height="856" alt="image" src="https://github.com/user-attachments/assets/073e76e1-6407-4ae1-9c6e-3c6161512054" />

### Блок 3: BuildContext, темы и Inherited-навигация (21–30)

21. **Адаптивный размер шрифта под экран:** Настройте размер текста заголовка как 5% от ширины экрана через `MediaQuery.sizeOf(context).width`.
<img width="1715" height="857" alt="image" src="https://github.com/user-attachments/assets/98dd1f0c-8a46-4264-99ac-4aa8b92ef877" />

22. **Кастомный показ диалога подтверждения:** Напишите функцию `Future<bool?> showConfirmDialog(BuildContext context)`, возвращающую выбор пользователя.
<img width="1716" height="853" alt="image" src="https://github.com/user-attachments/assets/2e3bf1d5-cea4-45d3-9efe-97d43fdf0e00" />

23. **Кнопка вызова SnackBar с отменой (Undo):** По нажатию на кнопку покажите всплывающее уведомление с кнопкой «Отменить действие».
<img width="1718" height="854" alt="image" src="https://github.com/user-attachments/assets/e1d9b3c5-d9ab-4152-bfb1-a7ca96b1c8e8" />

24. **Проверка доступности темной темы:** Выведите на экран текст «Активна темная тема» на основе проверки яркости платформы через контекст.
<img width="1718" height="861" alt="image" src="https://github.com/user-attachments/assets/3e81ca25-c5cf-4232-bf08-a4a28837d469" />

25. **Глубокий поиск формы (FormState):** Создайте вложенный виджет, который находит родительскую форму и вызывает метод сброса `reset()`.
<img width="1715" height="855" alt="image" src="https://github.com/user-attachments/assets/003a951e-4c84-4884-ba76-2c9adf06efed" />

26. **Определение наличия экранного выреза (Notch):** Выведите высоту верхнего отступа статус-бара через `MediaQuery.paddingOf(context).top`.
<img width="1718" height="858" alt="image" src="https://github.com/user-attachments/assets/f775c272-2605-4ffa-bd91-54aec8bdceb5" />

27. **Программное закрытие клавиатуры:** Реализуйте снятие фокуса с поля ввода по клику на свободную область экрана через `FocusScope.of(context).unfocus()`.
<img width="1719" height="859" alt="image" src="https://github.com/user-attachments/assets/2fca1400-8861-4544-b744-7b6a9a8facc9" />

28. **Чтение аргументов маршрута:** Извлеките переданные параметры экрана через `ModalRoute.of(context)!.settings.arguments`.
<img width="1718" height="862" alt="image" src="https://github.com/user-attachments/assets/7c916bf9-c461-4bbe-8f65-32d57106e8c5" />

29. **Динамический диалог выбора цвета:** Откройте диалоговое окно и передайте выбранный цвет обратно на вызывающий экран.
<img width="1717" height="861" alt="image" src="https://github.com/user-attachments/assets/8c87164d-0a99-4963-88e2-45571a90ab7e" />

30. **Изоляция локальной темы (Theme nesting):** Оберните отдельную карточку в локальный виджет `Theme`, переопределив цвет кнопок только внутри нее.
<img width="1721" height="862" alt="image" src="https://github.com/user-attachments/assets/ff4bf1c0-5d84-409b-b504-e0b1bacad8d9" />

### Блок 4: Управление состоянием и ключи (Keys) (31–40)

31. **Интерактивный список To-Do с перестановкой:** Реализуйте список задач с возможностью перетаскивания строк через `ReorderableListView` и `ValueKey`.
<img width="1718" height="859" alt="image" src="https://github.com/user-attachments/assets/598b42d7-62e1-40a2-b8d3-429c3b376687" />

32. **Удаление свайпом (Dismissible):** Сделайте удаление элементов карточек свайпом в сторону с обязательным уникальным `Key`.
<img width="1717" height="862" alt="image" src="https://github.com/user-attachments/assets/ed1cb238-c030-4e51-b467-004250f8ca5e" />

33. **Сброс формы по кнопке:** Используйте `GlobalKey<FormState>` для очистки 5 текстовых полей формы одним кликом.
<img width="1722" height="862" alt="image" src="https://github.com/user-attachments/assets/830ca96b-1c63-4c57-b2df-1d68f3d59227" />

34. **Сохранение позиции скролла при переключении табов:** Используйте `PageStorageKey` для сохранения положения списка при переходе между вкладками.
<img width="1719" height="856" alt="image" src="https://github.com/user-attachments/assets/089bfb6f-c200-4f78-b271-7bd8b9730557" />
<img width="1719" height="860" alt="image" src="https://github.com/user-attachments/assets/4352ac8d-8eb8-4476-a5c0-43c86556d4c8" />

35. **Анимация замены одного виджета другим:** Используйте `AnimatedSwitcher` с указанием разных ключей для запуска плавной анимации смены иконки.
<img width="1719" height="856" alt="image" src="https://github.com/user-attachments/assets/40cd470a-5ac4-4d41-82b4-85e1de7e7647" />
<img width="1719" height="856" alt="image" src="https://github.com/user-attachments/assets/247b9454-a4db-431b-9dfa-11d3342fbcf1" />

36. **Кастомный ObjectKey для сущности базы:** Примените `ObjectKey` для элементов каталога, сравниваемых по набору свойств.
<img width="1716" height="861" alt="image" src="https://github.com/user-attachments/assets/0a56689d-8af6-404f-8a8d-8f4ef19565e9" />

37. **Очистка стейта дочернего виджета:** Сбросьте состояние калькулятора внутри модального окна через замену `UniqueKey`.
<img width="1715" height="861" alt="image" src="https://github.com/user-attachments/assets/ea6286c6-bdc8-4146-ac75-2d0e5de51350" />

38. **Поиск размера отрендеренного виджета:** С помощью `GlobalKey` и `currentContext.size` определите реальную высоту карточки в пикселях.
<img width="1716" height="856" alt="image" src="https://github.com/user-attachments/assets/02e87e35-e002-42a0-a693-7ba63ec4f38f" />

39. **Предотвращение дублирования ключей:** Смоделируйте ошибку падения Flutter при создании двух одинаковых `GlobalKey` на одном экране и исправьте ее.
<img width="1723" height="856" alt="image" src="https://github.com/user-attachments/assets/12d9d55c-8dc5-44e2-b385-e06bb04dcba1" />

40. **Перемещение виджета между двумя родителями:** Реализуйте перенос видеоплеера из полноэкранного режима в плавающее окно с сохранением воспроизведения через `GlobalKey`.
<img width="1718" height="858" alt="image" src="https://github.com/user-attachments/assets/b2732295-99cf-419f-a22e-cd1b823fbaef" />

### Блок 5: Сложные каркасы Scaffold и композиция виджетов (41–50)

41. **Экран профиля с растягивающейся шапкой:** Сверстайте экран на базе `CustomScrollView` и `SliverAppBar`, плавно сворачивающейся при скролле.
<img width="1718" height="861" alt="image" src="https://github.com/user-attachments/assets/0a59d4ab-2e67-4e72-93de-1f8787a6d12d" />

42. **Плавающая нижняя шторка (Persistent BottomSheet):** Закрепите панель управления аудиоплеером над `BottomNavigationBar`.
<img width="1720" height="854" alt="image" src="https://github.com/user-attachments/assets/50e0762b-29f2-489e-80ac-d61f08046034" />

43. **Экран с несколькими плавающими кнопками:** Разместите две кнопки действия `FloatingActionButton` в ряд с аккуратными отступами.
<img width="1717" height="859" alt="image" src="https://github.com/user-attachments/assets/b49a8472-7675-4d1a-b292-ddd40bce3ba8" />

44. **Экран настроек с группированными секциями:** Сверстайте экран параметров приложения со скругленными серыми блоками настроек.
<img width="1714" height="858" alt="image" src="https://github.com/user-attachments/assets/5de95356-afc3-4a2b-b447-e77919f8f09d" />

45. **Шапка с кастомной формой выреза:** Сделайте волнообразную нижнюю границу `AppBar` с помощью свойства `shape`.
<img width="1719" height="854" alt="image" src="https://github.com/user-attachments/assets/fa11c359-9c76-4e00-96b6-802a574c3e41" />

46. **Экран оформления заказа с закрепленным подвалом:** Список покупок прокручивается, а панель с итоговой ценой и кнопкой оплаты намертво зафиксирована внизу.
<img width="1719" height="857" alt="image" src="https://github.com/user-attachments/assets/898628e4-57b2-423e-af5a-f94e8da26a9e" />

47. **Полноэкранный загрузочный оверлей:** Наложите полупрозрачный слой с индикатором загрузки поверх всего экрана `Scaffold` при отправке данных.
<img width="1717" height="859" alt="image" src="https://github.com/user-attachments/assets/758f2488-80b0-4820-8d5d-d8cd481c2623" />

48. **Боковое меню с анимацией профиля:** Сделайте кастомный `Drawer`, сворачивающий аватар пользователя в миниатюру при открытии подменю.
<img width="1718" height="857" alt="image" src="https://github.com/user-attachments/assets/2f322ef7-f300-4c5b-97b4-c489009181b3" />
<img width="1716" height="856" alt="image" src="https://github.com/user-attachments/assets/eb74ed01-e62b-4a34-8a0e-602746cb89b4" />

49. **Многоуровневый экран с вложенными навигаторами:** Создайте экран с собственной независимой навигацией внутри одной из вкладок `BottomNavigationBar`.
<img width="1720" height="854" alt="image" src="https://github.com/user-attachments/assets/cf8a8665-fe5a-44e5-bf4f-adf4c720b8ea" />
<img width="1720" height="855" alt="image" src="https://github.com/user-attachments/assets/5c2402d0-6c95-406b-8dce-d390f05669e2" />
<img width="1723" height="858" alt="image" src="https://github.com/user-attachments/assets/5935dbb9-c0f4-407c-b1d9-82a1a509956d" />
<img width="1720" height="858" alt="image" src="https://github.com/user-attachments/assets/4655bace-c867-4eac-8ce6-8a1e045d7ce0" />

50. **Итоговый комплексный экран мобильного банка (Production Screen):**
<img width="1718" height="858" alt="image" src="https://github.com/user-attachments/assets/d1295882-47d4-4ae9-82dd-7795c0b16e26" />

    - `Scaffold` с градиентным `AppBar` и кнопкой уведомлений со счетчиком.
    - Горизонтальная прокрутка пластиковых карт пользователя (`PageView`).
    - Быстрые действия круглыми кнопками (`Row` с равным распределением).
    - Список последних операций со свайпом для повтора платежа (`Dismissible` с `ValueKey`).
    - Полная декомпозиция: ни один отдельный виджет не превышает 50 строк кода.

---
