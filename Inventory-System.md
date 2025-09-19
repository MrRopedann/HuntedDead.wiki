0. Назначение

Инвентарь с грид-слотами, экипировкой, хотбаром, добычей (контейнеры) и «окрестностями». Один игрок. Данные — ScriptableObject. Сохранение — JSON. Без аллокаций в хот-путях.

1. Термины и основные классы

* ContainerDef — описание контейнера (размер сетки, 2D/3D).

* ContainerInstance — runtime-экземпляр контейнера (клетки, предметы).

* ItemDef — описание предмета (иконка, базовый размер, качества).

* GridItem — стек предмета в гриде (размер, VariantKey, qty).

* Placement — укладка и стекование (merge → placeAt → auto).

* PlayerInventory — карманы/рюкзак/экипировка игрока.

* Equipment — слоты экипировки и проверки совместимости.

* InventoryPanel — UI-грид (CellsRoot + ItemsRoot).

* LootPanel — обёртка над InventoryPanel для лута.

* EquipmentPanel — визуал слотов экипировки.

* HotbarController — 10 слотов быстрого доступа.

* DragController/DragGhost — перетаскивание.

* DbRegistry — реестр ItemDef, ContainerDef, HotbarDef.

* InventoryController — открытие/закрытие панелей, блокировка ввода.

* LootSourceChest — источник лута в мире.

* VicinityScanner/VicinityPanel — «окрестности».

* PlayerStateRelay/ActionGate — матрица разрешений по состояниям.

2. Подготовка ScriptableObject

1. Качества: создайте 3–5 QualityDef (Common…Legendary) с цветом.

2. ItemDef: для каждого предмета

* icon, is3D (обычно false), size2D (например 1×1 или 2×1),

* qualities[] (привязка тира → цвет),

* canRotate при необходимости.

3. ContainerDef:

* Pockets 4×2, Backpack 8×6, Chest 6×4.

* is3D=false, gridSize=(x,y,1).

4. HotbarDef: slots=10, ringCooldown=0.6.

5. DbRegistry (объект в сцене):

* allItems → перетащите все ItemDef.

* allContainers → Pockets, Backpack, Chest.

* hotbarDef → ваш HotbarDef.

3. Сцена и UI
3.1 Canvas

* Canvas + Canvas Scaler: Scale With Screen Size, 1920×1080, Match 0.5.

* EventSystem → InputSystemUIInputModule.

3.2 Панели

Иерархия:
`Canvas
  Panels (Horizontal Layout Group)
    Panel_Equipment (Layout Element Flex=1)
    Panel_Loot      (Layout Element Flex=2)
    Panel_Inventory (Layout Element Flex=1)
  DragCanvas (Canvas, Override Sorting, Order=10)
`

**Panels → Horizontal Layout Group:**

* Padding L=32 R=32 T=24 B=24, Spacing=24

* Control Child Size: Width=On Height=On

* Child Force Expand: Width=Off Height=On

Panel_Inventory и Panel_Loot (оба одинаково)
`
Panel_X
  Frame (Image, RectMask2D)
    CellsRoot (GridLayoutGroup)
    ItemsRoot (RectTransform)
`
* CellsRoot → GridLayoutGroup: Cell 64×64, Spacing 10×10, Upper Left.

* На Panel_X повесь InventoryPanel:
 cellsRoot=CellsRoot, itemsRoot=ItemsRoot, cellPrefab=Cell_Grid, itemPrefab=Cell_Item, db=_App/DbRegistry, drag=DragController.

* На Panel_Loot добавь LootPanel, grid = (InventoryPanel) Panel_Loot.

Panel_Equipment

* Внутри Frame выстрой слоты с Vertical/Horizontal Layout Group.

* На корне — EquipmentPanel со ссылками на слоты (имена слотов должны совпадать с логикой Equipment.CanEquip).

3.3 DragCanvas
`
DragCanvas (Canvas: Screen Space Overlay, Order=10)
  DragGhost (Image, Raycast Target=Off, size ~64)
  DragController
`

* DragGhost → компонент DragGhost с полем img=Image.
* DragController:
ghost=DragGhost, stateRelay=Player/PlayerStateRelay,
equipPanel=Panel_Equipment/EquipmentPanel,
hotbar=Hotbar/HotbarController,
playerInv=Player/PlayerInventory.

3.4 Хотбар

* Объект Hotbar с 10 дочерними слотами. В каждом:

     * Icon (Image, Preserve Aspect=On, Raycast Off),

     * Cooldown (Image Filled Radial 360, Origin Top, alpha≈0.5, Raycast Off).

* HotbarController:
def=HotbarDef, slotIcons = все Icon по порядку, slotCooldowns = все Cooldown.

4. Игрок и контроллер

* На Player:

    * PlayerInventory (заполните контейнеры: Pockets, Backpack и т.п.).

    * PlayerStateRelay.

* Камера: CameraController (поля ввода, SetUiBlock(bool) используется контроллером).

* В сцене: InventoryController (на UI-корне или отдельном объекте).
Заполните: playerInv, stateRelay, ссылки на панели, inventoryRoot (корень UI, если есть), cam, playerCtrl.

5. Инпут

В Input Actions создайте карту UI:

ToggleInventory → Tab → InputRouter.OnToggleInventory

OpenLoot/Interact → F → InputRouter.OnOpenLoot (raycast по центру/под курсором).

Свяжите InputRouter с InventoryController.


6. Поведение и правила
6.1 Открытие/закрытие

Tab → показывает все три панели: Экипировка, Добыча (пустой грид или привязанный источник), Инвентарь.

При открытии: курсор включён, камера и движение блокируются (CameraController.SetUiBlock(true), ThirdPersonController.enabled=false).

При закрытии: обратное.

6.2 Добыча (сундуки)

На префаб контейнера в мире повесь LootSourceChest с chestDef.

В OpenLoot: src.Open() → panelLoot.Bind(c) → показать панели.

Панель добычи — тот же грид, что инвентарь: перетаскивай предметы.

6.3 Перетаскивание

ЛКМ по предмету → BeginDrag (предмет временно удаляется из контейнера источника).

Наведи на грид назначения и отпусти:

сначала merge в существующие стаки,

затем TryPlaceAt в выбранную клетку,

затем автоукладка.

R — поворот предмета.

Shift-drag (если включено в вашем коде) — сплит стека.

Хотбар: дроп на иконку хотбара создаёт ссылку (предмет остаётся в инвентаре).

Экипировка: дроп на слот, если Equipment.CanEquip разрешает.

6.4 Окрестности

VicinityScanner агрегирует лежащие предметы вокруг.

VicinityPanel.Refresh() строит временный ContainerInstance и биндит в грид для перетаскивания.

6.5 Состояния

ActionGate запрещает UI-действия вне Normal:

В Sprinting/Combat/Stunned — запреты согласно матрице (открытие лута, вложенные контейнеры, перемещение в UI, дроп, хотбар для оружия и т.д.).

Вход в Combat при уроне. Выход по таймеру T без боя.

7. Сохранение/загрузка

JSON локально (см. Save/SaveSystem.cs).

Сохраняйте VariantKey и qty. При загрузке ищите ItemDef в DbRegistry.

После загрузки: создайте ContainerInstance и вызовите Bind() панелей.

8. Производительность

Не аллоцируйте в Update/LateUpdate.

Пульте временные списки (ListPool<T>).

Не ищите Find* в циклах.

Старайтесь пересоздавать UI-элементы только при Redraw.

9. Добавление нового предмета

Создать ItemDef. Заполнить icon, size2D, qualities, canRotate.

Добавить в DbRegistry.allItems.

При необходимости — в тест-посев (скрипт сидера) или положить в сундук.

10. Добавление нового контейнера

Создать ContainerDef с нужным gridSize.

Добавить в DbRegistry.allContainers.

Прописать в PlayerInventory (если это карман/рюкзак) или в LootSourceChest.

11. Чек-лист инспектора (минимум)

Panel_Inventory → InventoryPanel: все поля заданы.

Panel_Loot → InventoryPanel + LootPanel.grid = этот InventoryPanel.

Panel_Equipment → EquipmentPanel: слоты назначены.

DragCanvas → DragController: ghost, stateRelay, equipPanel, hotbar, playerInv.

DbRegistry: списки заполнены.

InventoryController: все рефы проставлены.

CellsRoot: есть GridLayoutGroup.

EventSystem: InputSystemUIInputModule.

12. Типовые ошибки и решения

Пустая панель/крэш в OnEnable: InventoryPanel.bound.def == null → не вызывать Redraw до Bind.

Центр не рисуется по Tab: у LootPanel.grid нет Bind. Привяжите плейсхолдер lootEmptyDef или не зовите Redraw() без источника.

Дроп не складывает: убедиться, что Placement.MergeIntoExisting вызывается до TryPlaceAt.

Иконка тянется на весь экран: DragGhost — Raycast Target=Off, размер ~64, Canvas Sorting выше.

Вращение у края не кладётся: кламп ячейки с учётом текущего размера (перегрузка ScreenToCell(..., size)).

13. Публичные точки расширения

Equipment.CanEquip — правила совместимости.

Placement — политика стекования/приоритета укладки.

VicinityScanner — критерии подбора предметов вокруг.

SaveSystem — шифрование/слоты/пути хранения.

HotbarController — правила «активации» слота и расходования.

14. Быстрый запуск теста

Создать Chest в мире с LootSourceChest и chestDef=Chest.

Засеять предметы в ContainerInstance сундука (в редакторе/скриптом).

Запустить. Нажать F на сундуке → открываются 3 панели.

Перетаскивать предметы: из центра в правую панель; R — поворот; хотбар — дроп на слот.