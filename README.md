# mate-themes

## macOS Theme for MATE Desktop

### Установка на FreeBSD

1. Создайте директорию для темы:
```bash
mkdir -p ~/.themes/macos-mate-theme
```

### Настройка панелей MATE для вида macOS

#### Верхняя панель (меню):

1. Правой кнопкой на панели → `Add to Panel`
1. Добавьте:

`Menu Bar` (системное меню)
`Clock` (часы)
`Notification Area` (область уведомлений)
`Keyboard Layout Switcher` (раскладка клавиатуры)
`Volume Control` (громкость)
`Network Monitor` (WiFi)
`Bluetooth Manager` (если нужен)

#### Нижняя панель (Dock):

1. Создайте новую панель внизу экрана
1. Настройки панели:
Размер: 48-56px
Расширить панель: Да
Стиль панели: Прозрачный
Скрывать автоматически: Включить

1. Добавьте:
Show Desktop слева
Window List (настроить как dock)
Workspace Switcher справа

#### Дополнительные настройки

1. В `Control Center` → `Windows`:
Выберите тему оформления окон `macOS Theme`
Кнопки разместить: `Слева`

1. Для лучшего вида установите иконки в стиле macOS:
```bash
pkg install mate-icon-theme-faenza
```

1. Настройте шрифты:
- Системный шрифт: `Liberation Sans` или `DejaVu Sans`
- Размер: `11-12pt`

#### Дополнительные рекомендации:

1. **Для док-панели** можно установить Plank:
```bash
pkg install plank
```

1. Шрифты macOS-like:
```bash
pkg install freefont-ttf dejavu
```

1. Полная macOS-подобная среда:
- Установите latte-dock для более аутентичного док-а
- Используйте иконки Numix или Moka
