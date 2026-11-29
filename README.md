# MD3-Windows-V2

Rainmeter-сборка в стиле MD3 для Windows 10/11 с виджетами, панелью задач, быстрыми настройками и стартовым меню.

## Состав

- Часы и дата
- Музыка и исполнитель через NowPlaying
- Погода через Open-Meteo
- CPU и RAM
- Батарея
- Нижняя панель задач
- Стартовое меню
- Быстрые настройки
- Меню питания

## Установка

1. Установите [Rainmeter](https://www.rainmeter.net/).
2. Скопируйте папку `Skins\MD3-Windows` в:

```text
%USERPROFILE%\Documents\Rainmeter\Skins\
```

3. В Rainmeter Manager откройте `MD3-Windows\Loader.ini` и загрузите скин.

## Стартовые файлы

- `Skins\MD3-Windows\Loader.ini` — загрузчик всей сборки
- `Skins\MD3-Windows\Widgets\Clock.ini` — часы
- `Skins\MD3-Windows\Widgets\Music.ini` — музыка
- `Skins\MD3-Windows\Widgets\Weather.ini` — погода
- `Skins\MD3-Windows\Widgets\System.ini` — система и батарея
- `Skins\MD3-Windows\Taskbar\Taskbar.ini` — нижняя панель
- `Skins\MD3-Windows\StartMenu\StartMenu.ini` — стартовое меню
- `Skins\MD3-Windows\QuickSettings\QuickSettings.ini` — быстрые настройки

Цвета и общие параметры находятся в `Skins\MD3-Windows\@Resources\Variables.inc`.
