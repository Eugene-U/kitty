# kitty config

Личная конфигурация [kitty](https://sw.kovidgoyal.net/kitty/): шрифт **JetBrains Mono Nerd Font**
и палитра **Dracula**.

## Файлы

| Файл | Назначение |
| --- | --- |
| `kitty.conf` | Конфиг kitty: шрифт, палитра Dracula, отключённый звуковой сигнал |

## Шрифт

- семейство — `JetBrains Mono Nerd Font`, размер `11`;
- начертания `Bold`, `Italic` и `Bold Italic` указаны явно
  (`bold_font`, `italic_font`, `bold_italic_font`), чтобы kitty не синтезировал их.

## Тема

Палитра **Dracula**:

- `foreground` — `#f8f8f2`, `background` — `#282a36`;
- выделение: `selection_background` — `#44475a`, `selection_foreground` — `#ffffff`.

ANSI-цвета (`color0`–`color7` — обычные оттенки, `color8`–`color15` — яркие):

| Слот | Обычный | Яркий |
| --- | --- | --- |
| Чёрный | `#21222c` | `#4d4d4d` |
| Красный | `#ff5555` | `#ff6e6e` |
| Зелёный | `#50fa7b` | `#69ff94` |
| Жёлтый | `#f1fa8c` | `#ffffa5` |
| Синий | `#bd93f9` | `#d6acff` |
| Фиолетовый | `#ff79c6` | `#ff92df` |
| Голубой | `#8be9fd` | `#a4ffff` |
| Белый | `#bfbfbf` | `#ffffff` |

## Прочее

- `enable_audio_bell no` — звуковой сигнал отключён;
- `confirm_os_window_close 0` — окно закрывается без подтверждения.

## Перезагрузка конфига

kitty читает `~/.config/kitty/kitty.conf` при запуске; изменения можно применить на лету:

```bash
kitty @ load-config
```

## Зависимости

- `kitty`;
- шрифт `JetBrains Mono Nerd Font` с начертаниями Regular, Bold, Italic и Bold Italic.
