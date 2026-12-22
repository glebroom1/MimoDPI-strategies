# MimoDPI · каталоги стратегий

[Приложение](https://github.com/glebroom1/MimoDPI) · [Android](android.json) · [Windows](windows.json)

Каталоги обновляются независимо: Android использует `android.json`, Windows — `windows.json`. Windows пока содержит метаданные 24 обычных встроенных профилей, без неподтверждённых мобильных профилей. Параметры движков не взаимозаменяемы.

## Android

В скобках указан оператор из отзыва. Имя перед скобками принадлежит участнику, который поделился настройкой. Оно не обязательно указывает на первоначального автора. Отзывы могут расходиться даже в одной сети.

| Профиль | Что сообщили пользователи | Источники |
| --- | --- | --- |
| shikich (Билайн, МТС) | МТС · Москва. Билайн · регион не указан. Есть и отрицательный отзыв. | [shikich · 2026-06-09](https://github.com/dovecoteescapee/ByeDPIAndroid/issues/424#issuecomment-4659837554) · [becket1337 · 2026-06-10](https://github.com/dovecoteescapee/ByeDPIAndroid/issues/424#issuecomment-4670440269) · [Dec0ld · 2026-06-15](https://github.com/dovecoteescapee/ByeDPIAndroid/issues/424#issuecomment-4709818851) · [Dec0ld · 2026-09-19](https://github.com/dovecoteescapee/ByeDPIAndroid/issues/424#issuecomment-5744078158) · [dimka40185 · 2026-06-10](https://github.com/dovecoteescapee/ByeDPIAndroid/issues/424#issuecomment-4666458654) |
| btpycax / project00-hub (Т2, Ростелеком, МегаФон) | Т2 и Ростелеком · Новгородская область. МегаФон · Ленинградская область. На Т2 в Иркутской области видео не загрузилось. | [btpycax · 2026-06-01](https://github.com/hufrea/byedpi/issues/291#issuecomment-4595384026) · [project00-hub · 2026-10-20](https://github.com/dovecoteescapee/ByeDPIAndroid/issues/439#issuecomment-6287509346) · [raku6ka · 2026-06-06](https://github.com/hufrea/byedpi/issues/291#issuecomment-4638515957) · [Rus1k-1991 · 2026-10-21](https://github.com/dovecoteescapee/ByeDPIAndroid/issues/441#issuecomment-6320013803) |
| project00-hub №2 (МегаФон) | Ленинградская область. Обычные видео работали, Shorts нестабильны. Есть отрицательный отзыв. | [project00-hub · 2026-10-20](https://github.com/dovecoteescapee/ByeDPIAndroid/issues/439#issuecomment-6287509346) · [Rus1k-1991 · 2026-10-21](https://github.com/dovecoteescapee/ByeDPIAndroid/issues/441#issuecomment-6320013803) |
| fapzeg (МегаФон) | Регион не указан. Автор также менял DNS. Приложение оставляет системный DNS. | [fapzeg · 2026-10-21](https://github.com/dovecoteescapee/ByeDPIAndroid/issues/441#issuecomment-6317984494) |

Для проверки запустите одно и то же видео с выключенным и включённым профилем. Убедитесь, что меняются кадры и после перемотки продолжается воспроизведение. Загрузка обложки сама по себе ничего не говорит о воспроизведении.

## Как предложить профиль

В предложении изменения укажите источник, оператора, регион, дату, тип сети и результат теста видео. Удалите личные данные. Для одинаковых параметров добавьте отзыв в `reports` существующей записи.

Тестовая сборка MimoDPI для YouTube читает `android.json` по кнопке обновления. При изменении набора увеличьте `revision`. Стабильный идентификатор `id` сохраняет выбор пользователя. В `args` каждому параметру соответствует отдельная строка. Допускаются только параметры, которые поддерживает приложение. Этот файл не предназначен для Windows или для прямого импорта в zapret GUI beta7.
