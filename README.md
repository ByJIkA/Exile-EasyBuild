# Exile EasyBuild 0.2.33

**Собери персонажа по чужому PoB и найди нужную вещь на трейде в один клик.** Бесплатный помощник для Path of Exile 1 на Windows 11 x64. Движок Path of Building Community Fork 2.68.1 входит в установщик.

**[Скачать для Windows x64 · Download for Windows x64](https://github.com/ByJIkA/Exile-EasyBuild/releases/download/v0.2.33/ExileEasyBuild-0.2.33-Windows-x64.exe)** · [GitHub Release](https://github.com/ByJIkA/Exile-EasyBuild/releases/tag/v0.2.33) · [English](#english)

## Как собрать билд по гайду

1. Нажми **«Загрузить билд»** и вставь код PoB или ссылку на pobb.in. Подойдут также poedb.tw/pob, ссылка на персонажа PoE 1 с poe.ninja или видео на YouTube со ссылками на билды в описании.
2. Открой **«Собрать билд»**. Слева выбери этап, к которому стремишься. Справа загрузи своего персонажа или выбери предыдущий этап гайда. Включи **«Выделить различия»**, чтобы приглушить совпадающие предметы. Кольца и флаконы сравниваются между слотами.
3. Перетащи вещь слева на подходящий слот справа. PoB покажет, как изменятся урон, EHP и максимальный выдерживаемый удар **у твоего персонажа**. Клик по примеренной вещи вернёт исходную. Через **«Добавить предмет»** можно примерить и вещь, скопированную с трейда.

![Компактное сравнение экипировки. Слева целевой билд, справа персонаж.](screenshots/v0.2.11/gear-ru.png)

### Купить похожую вещь

Нажми на предмет **в левом стенде**. В системном браузере откроется официальный трейд PoE с уже заполненными фильтрами. Например, для перчаток из гайда можно искать те же свойства с любыми значениями. Если нужен шестилинк, включи **«Соединения»** в правилах поиска. Лигу, способ покупки, имплиситы, значения свойств и количество гнёзд тоже можно выбрать там.

![Правила поиска торговли в русском интерфейсе](screenshots/v0.2.11/trade-ru.png)

### Что нового в 0.2.33

- **Импорт из PoE Trade.** Мастер распознаёт оба числа в строках урона и разделяет однозначные суммы префикса и суффикса. При импорте спирального кольца учитывается усиление суффиксов.
- **Единый язык.** «Автокрафт» берёт язык из верхней панели EasyBuild. Компактная раскладка помогает читать карточки в узком окне.
- **Переход с Alt Roller 1.0.30.** Нажми «Перейти на EasyBuild», обнови EasyBuild и выбери «Завершить переход». Старое приложение удалится, а настройки и история останутся в «Автокрафте».
- **Автокрафт.** Alt Roller встроен в EasyBuild. История, симулятор и список предметов входят в общий установщик. Обновления и сообщения об ошибках доступны в этом репозитории.
- **Инструкция.** Во вкладке «Автокрафт» собраны шаги первого крафта, сочетания клавиш и примеры настройки валюты и условий.

### Мгновенная покупка

- **Мгновенная покупка.** В «Собрать билд → Умения» способ покупки можно выбрать рядом с набором камней. Один выбор действует для камней и экипировки. Для новых настроек по умолчанию включена «Мгновенная покупка». Ранее сохранённый способ покупки восстанавливается при обновлении.

### Деревья 3.30 и кэш замен

- **Деревья пассивных умений PoE 3.30.** Можно импортировать билды с деревом 3.30 и выбирать сохранённые в PoB варианты дерева. После пересчёта некоторые показатели старых билдов могут отличаться от значений предыдущего движка.
- **Кэш в «Что заменить сначала».** Если снять примеренную вещь и вернуться к уже рассчитанному комплекту, список замен сразу восстановится из кэша. Для нового комплекта расчёт запускается в PoB. Кэш хранит до четырёх комплектов и очищается при закрытии приложения.

### Сохранение выбранного акта

В **«Собрать билд» → «Умения»** выбери **Act 2** и закрой приложение через **«Сохранить и выйти»**. При следующем запуске откроются «Умения» с тем же набором камней. Выбор запоминается отдельно для каждого билда и каждой стороны сравнения.

### Выбранное дерево тоже сохраняется

Выбери, например, дерево на 24-й уровень и нажми **«Сохранить и выйти»**. При следующем запуске откроется тот же вариант. Выбор запоминается для каждого билда и отдельно для целевого билда и твоего персонажа.

В «Дерево» или «Собрать билд» → «Дерево» открой **«Вариант дерева»**. Список берётся из текущего PoB. Например, в первом этапе гайда Leveling (Absolution) доступны деревья для уровней 12, 24, 31, 40, 50, 60 и 73. Просмотр меняет только дерево на экране; текущий этап, экипировка и камни сохраняются.

![Предпросмотр дерева прокачки из гайда](screenshots/v0.2.13/leveling-trees.png)

### Камни по актам

Открой **«Собрать билд» → «Умения»** и выбери набор камней автора. Для гайда по прокачке доступны Act 1, Act 2, Act 3 и Act 4-10, если они сохранены в PoB. Вкладка работает и с одним загруженным билдом. При сравнении двух персонажей набор выбирается отдельно для каждой стороны.

Нажми на **название камня**, чтобы скопировать его. Клик по **иконке** открывает поиск по уровню и качеству на трейде.

![Камни первого акта и копирование Summon Raging Spirit](screenshots/v0.2.12/act-gems.png)

**Уже пользуешься приложением?** При запуске клиент проверяет версию. Кнопка появляется, когда доступно обновление. Для установки нажми **«Обновить приложение» → «Скачать обновление» → «Сохранить и перезапустить»**. Клиент сохранит билд, этап, временную сумку и примерки перед установкой. Для первого запуска или старой версии без кнопки обновления используй установщик выше.

## English

**Build toward someone else’s PoB and find the gear on the official trade site in one click.** Exile EasyBuild is a free Path of Exile 1 companion for Windows 11 x64. The installer includes Path of Building Community Fork 2.68.1.

**[Download v0.2.33 for Windows x64](https://github.com/ByJIkA/Exile-EasyBuild/releases/download/v0.2.33/ExileEasyBuild-0.2.33-Windows-x64.exe)**

1. Select **Load build** and paste a PoB code or pobb.in link. You can also import a poedb.tw/pob link, a PoE 1 character from poe.ninja, or a YouTube guide with supported build links in its description.
2. Open **Build planner**. Choose your target stage on the left. Import your character or select an earlier stage on the right. Highlight differences to dim matching gear. The planner matches rings and flasks even when their slots differ.
3. Drag an item from the target onto your character. PoB recalculates your damage, effective hit pool and maximum hit taken. Click the fitted item to restore the original. You can also paste an item copied from trade into the temporary bag and try it on.

![Compact build planner with target and character gear side by side](screenshots/v0.2.11/gear-en.png)

### One-click trade search

Click an item **on the left gear stand** to open the official PoE trade site in your browser with filters filled in. Looking for gloves with the same modifiers? Leave modifier values off to include different rolls. Need a six-link? Enable the links filter. You can also choose the league, purchase method, implicits and socket count.

![Trade search options in the English interface](screenshots/v0.2.11/trade-en.png)

### What’s new in 0.2.33

- **PoE Trade import.** The wizard reads both numbers in damage ranges and resolves unambiguous combined prefix and suffix values. Helical Ring suffix magnitudes are taken into account.
- **One language setting.** Auto Craft follows the language selected in the EasyBuild top bar. A compact layout keeps the cards readable in narrow windows.
- **Migration from Alt Roller 1.0.30.** Click Switch to EasyBuild, update EasyBuild, then choose Finish migration to remove the old app and keep your settings and history in Auto Craft.
- **Auto Craft.** Alt Roller is built into EasyBuild. History, the simulator and saved items are included in the shared installer. This repository hosts updates and issue reports.
- **Instructions.** Open Auto Craft for a first-craft walkthrough, shortcuts, currency modes and examples of stopping conditions.

### Instant Buyout

- **Instant Buyout.** In Build planner → Skills, choose a purchase method next to the gem set. The same choice applies to gems and gear. Instant Buyout is the default for new trade settings. Updates keep any saved purchase method.

### PoE 3.30 passive trees and cached upgrades

- **PoE 3.30 passive trees.** You can import builds with 3.30 trees and select the tree variants saved in PoB. Some stats on older builds may change when recalculated with the new engine.
- **Cached results in What to upgrade first.** Remove a tried-on item to return to a cached loadout and see its recommendations immediately. PoB runs the calculations for new loadouts. The cache holds up to four loadouts and clears when you close the app.

### Remember your act

Open **Build planner → Skills**, choose **Act 2**, and select **Save and exit**. Your next launch restores Skills with the same gem set. Each build and each side of the comparison keeps its own choice.

### Your tree choice is remembered too

Select a tree, such as the level 24 variant, and choose **Save and exit**. The next launch restores that choice. Each build keeps its own selection, with separate choices for your target and character.

Open **Tree** or **Build planner → Tree**, then choose a **Tree variant** from the current PoB. The Leveling (Absolution) example includes trees for levels 12, 24, 31, 40, 50, 60 and 73. You can preview each allocation while keeping the same build stage, items and gems.

### Gems by act

Open **Build planner → Skills** to browse the gem sets saved by the guide author, including per-act setups. Only one build is needed. When comparing two builds, choose a set independently on each side.

Click a **gem name** to copy it. Click its **icon** to search trade for the displayed level and quality.

**Already installed?** The app checks for updates at launch. The update button appears when a newer release is available. To install it, choose **Update app → Download update → Save and restart**. The client saves your build, selected stage, bag and gear previews before installing. For a first install or a version without the update button, use the Windows installer above.

[Сообщить об ошибке · Report an issue](https://github.com/ByJIkA/Exile-EasyBuild/issues) · [Path of Building Community Fork](https://github.com/PathOfBuildingCommunity/PathOfBuilding)

Exile EasyBuild — независимый проект, не связанный с Grinding Gear Games и не одобренный ими. Exile EasyBuild is not affiliated with or endorsed by Grinding Gear Games.
