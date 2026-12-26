# Проверка и релиз

## Сборка рядом с рабочей

Две копии с одной домашней папкой запускать нельзя: они пишут один `scan.json`, и при
разных `currentPricing` каждая будет пересчитывать всё за другой. Поэтому сборку
проверяем с временной папкой:

```
H=/tmp/lnhome; mkdir -p $H/.limitnotifier $H/Library/Logs $H/Library/Preferences
ln -sfn ~/.claude $H/.claude; ln -sfn ~/.local $H/.local; ln -sfn ~/Library/Keychains $H/Library/Keychains
CFFIXED_USER_HOME=$H build/LimitNotifier.app/Contents/MacOS/LimitNotifier
```

Лог будет в `$H/Library/Logs/limitnotifier.log`. Первый запуск считает всю историю.
READY ALERTS в такой копии не включать: `.claude` там ссылка на настоящую папку, и хук
пропишется в рабочий `settings.json`.

## Релиз

1. Номер версии в `Resources/Info.plist` и в значке README, коммит. Именно до сборки: хэш коммита вшивается в приложение.
2. `./notarize.sh`: сборка, подпись, нотаризация, штамп. Ключ берётся из `notary.env`.
3. `git push`, потом `gh release create vX.Y build/LimitNotifier.zip`.
4. В репозитории `homebrew-tap` поменять `version` и `sha256` этого же zip.

## READY ALERTS

Работает только после кнопки в панели: она ставит хук в
`~/.claude/settings.json`. Нет хука, в логе `уведомления выкл`.
