Что это

Модульное оружие на префабах с конфигом (Gun + GunConfig), тест-обвязка (WeaponSwitcherStandalone + ShooterStandalone), HUD, режимы огня, трассер, перезарядка с магазином, эффекты и звуки.

Состав

GunConfig (SO) — все статы, VFX/SFX, режимы огня, перезарядка, трассер.

Gun (MonoBehaviour) — поведение ствола. Берёт данные из GunConfig.

WeaponSwitcherStandalone — спаун и переключение префабов оружия в тестовой сцене.

ShooterStandalone — входы (стрельба/перезарядка/прицел/переключение режима), обновление HUD.

BulletTrail — анимация трассера (линейка/луч).

IDamageable / Damageable — цель для урона.

HUD: AmmoLabel, ModeLabel (TMP Text).

Быстрый старт

Создай GunConfig: Create → Weapons → Gun Config.

Подготовь префаб оружия:

Сетки: Muzzle (дульный срез), Mag (меш магазина).

На корне добавь Gun и назначь GunConfig.

В контекст-меню Gun → Auto-Bind Sockets (создаст MagHome/MagOut, если нужно).

Звуки: либо повесь AudioSource, либо Gun добавит сам.

Эффекты: в GunConfig укажи

muzzleVFXPrefab = вспышка/дым (например, FX_Gunshot_01),

trailVFX = трассер (например, Bullet_Trail_FX),

impactVFX = попадание.

Тест-сцена:

Пусть в сцене лежит WeaponSwitcherStandalone (mount + UI — dropdown/кнопки/лейбл).

Положи ShooterStandalone на любой объект, привяжи switcher.

HUD: создай TMP тексты AmmoLabel и ModeLabel. ShooterStandalone найдёт их по имени автоматически (или свяжи вручную).

Запусти. Управление по умолчанию:

Стрельба ЛКМ, прицел ПКМ, перезарядка R.

Режим огня — B.

Смена оружия: Q/E, цифры 1–9, либо UI.

В тесте вращение префаба стрелками, зум — колесом.

GunConfig — ключевые поля

Stats: damage, rpm, range, spreadHipDeg/ spreadAimDeg, magazineSize, startReserve, hitMask.

Fire Modes: включи Semi / Burst / Auto, burstCount, burstRpm.

VFX: muzzleVFXPrefab, reuseMuzzleVFX (true — кэшируем систему у дула; false — инстансим на каждый выстрел), impactVFX.

Tracer: trailVFX, tracerSpeed, tracerLifeAfter.

Reload: точки Mag, MagHome, MagOut (создастся, если нет), времена magOutTime/magInTime, reloadHoldTime, дроп-магазина droppedMagPrefab, звуки magOutSfx/magInSfx.

SFX: shotSfx, drySfx.

Gun — что умеет

Стрельба: луч (raycast) с разбросом, урон в IDamageable, VFX/SFX, трассер.

Режимы: Semi / Burst / Auto. Метод переключения вызывается из контроллера входов.

Перезарядка: вынимает магазин по кривой, опционально роняет клон, вставляет новый, переносит патроны reserve → mag.

Прицел: влияет на разброс.

HUD: отдаёт имя, текущие/резерв патроны и строку режима.

**## # Публичный контракт (для входов/HUD)**

```C#
public interface IWeaponTestable {
  bool   IsAutomatic { get; }
  void   Fire();           // тик выстрела (зажатая в авто, одиночная в semi)
  void   Reload();
  void   StartAim();
  void   StopAim();

  // HUD
  int    CurrentAmmo { get; }
  int    ReserveAmmo { get; }
  string DisplayName { get; }
  void   CycleFireMode();
  string FireModeName { get; }
}

ShooterStandalone — входы и HUD

Входы (New Input System):

"Fire" = <Mouse>/leftButton, "Reload" = R, "Aim" = <Mouse>/rightButton, "ToggleMode" = B.

HUD:

AmmoLabel = "{ammo} / {reserve}", ModeLabel = "MODE: {SEMI|BURST|AUTO}".

Автопривязка лейблов по имени включена.

WeaponSwitcherStandalone — тестовый выбор

Источник префабов: список в инспекторе или autoscan из Resources (по resourcesPath).

Управление: Q/E, цифры 1–9, UI dropdown/кнопки.

Вращение стрелками, колесо — зум.

Метка активного показывает имя префаба.

Эффекты: рекомендации

Вспышка: отключи Looping, Rate over Time = 0, один Burst, краткий Start Lifetime (0.03–0.08).

Дым: отдельная система в префабе. Simulation Space = World, Gravity Modifier с минусом, шум, плавное растворение.

Проблема «пламя не гаснет»: см. выше — никаких лупов, либо запускай только нужные ParticleSystem, не весь иерархический префаб.

Трассер

trailVFX должен содержать BulletTrail или добавить его на лету.

Скорость подбирай так, чтобы визуально «догонял» попадание (tracerSpeed 150–250 для штурмовых, 800–900 снайпер).

Аудио

На префабе AudioSource без Play On Awake, Loop = off.

Если не добавлен — Gun создаст и настроит.

shotSfx, drySfx, magOutSfx, magInSfx — клади в GunConfig.

Пресеты статов

Штурмовая (AR): damage 28–35, rpm 600–750, range 200–300, spreadHip 1.5–2.2, spreadAim 0.2–0.35, mag 30, tracerSpeed 180.

Снайперка (bolt): damage 120–160, rpm 45–60, range 800–1200, spreadHip 3–4, spreadAim 0.03–0.08, mag 5, tracerSpeed 850.

Диагностика и частые ошибки

В консоли SerializedObject/TransformInspector null при смене оружия в редакторе: удалялся выделенный объект. Решение: использовать SafeDestroy (уже в WeaponSwitcherStandalone) и selectionFallback.

ModeLabel пустой: нет IWeaponTestable на активном префабе или не найден лейбл. Проверь, что висит Gun, а текст называется ModeLabel или привязан вручную.

Audio не играет: нет AudioSource и/или нулевой volume; проверь клипы в GunConfig.

Пламя «стреляет» после выстрела: отключить луп/поток на пламени, либо запускать только нужные PS.

Расширения

Отдача: позднее (в персонаже). Хук события отдачи можно добавить в Gun (OnRecoil) и подписать контроллер камеры.

Инвентарь/боеприпасы: когда интегрируешь — добавь к Gun интерфейс потребителя патронов и прокинь калибр.

Анимация: текущая перезарядка процедурная на трансформах магазина; при переходе на Animator оставь точки MagHome/MagOut как референс.

Мини-чеклист перед экспортом префаба

Есть Muzzle, Mag (и/или Auto-Bind).

Назначен GunConfig с клипами и FX.

Проверены режимы огня, HUD обновляется.

В редакторе нет лупящихся систем на пламени.

Маски слоёв hitMask исключают слой с самим оружием/игроком.

FAQ

Как добавить новый ствол?
Создай GunConfig → продублируй префаб → назначь конфиг → Auto-Bind → положи в список switcher’а.

Как включить только одиночные?
В GunConfig отключи Auto/Burst, оставь Semi.

Как сделать «сухой» клик?
Назначь drySfx, оставь патронов 0.

Как ускорить трассер?
Подними tracerSpeed, сократи tracerLifeAfter.
```