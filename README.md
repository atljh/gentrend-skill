# Скил GenTrend для Claude Code

Просишь Claude обычными словами, получаешь готовый ролик или картинку рядом с исходником. Рендерит [GenTrend](https://gentrend.ai), оплата идёт кредитами с твоего баланса.

## Что умеет

| Задача | Как попросить |
|---|---|
| Оживить фото | «Сделай видео из photo.jpg на 5 секунд: человек поворачивается к камере и улыбается» |
| Повторить движение из клипа | «Пусть человек с photo.jpg повторит танец из dance.mp4» |
| Озвучить персонажа | «Пусть персонаж с photo.jpg скажет эту фразу голосом из voice.wav» |
| Сделать видео по описанию | «Сделай вертикальный ролик: бутылка на деревянном столе, камера медленно приближается» |
| Изменить фото | «Замени фон на photo.jpg на ночной город, лицо и одежду не трогай» |
| Нарисовать картинку | «Нарисуй обложку: неоновый город под дождём, 16:9» |
| Улучшить видео | «Сделай clip.mp4 чётче, в 1080p» |

Claude сам:

1. берёт с сервера актуальный список моделей и цен и выбирает подходящую;
2. называет модель, длину и цену и ждёт твоего согласия;
3. готовит файлы: поворот, кадрирование, формат;
4. пишет промпт, если ты его не дал;
5. запускает рендер, дожидается его и сохраняет файл рядом с исходником;
6. проверяет результат и говорит, сколько потрачено и сколько осталось.

Если рендер не удался, кредиты возвращаются сами, а Claude объясняет причину и предлагает, что изменить.

## Модели

Wan 3.0, HappyWan, Seedance 2.0 и 2.5, Gemini Omni Flash, GenTrendMod, Nano Banana Pro, Seedream 5 Pro, GPT Image 2 и Video Enhancer. Состав и цены меняются, текущие смотри в [таблице](https://gentrend.ai/ru/developers#models).

## Установка

Нужны [Claude Code](https://claude.com/claude-code), `curl` и `jq`. Для подготовки фото и видео пригодится `ffmpeg`.

```bash
git clone https://github.com/atljh/gentrend-skill ~/.claude/skills/gentrend
```

Или без git:

```bash
mkdir -p ~/.claude/skills/gentrend
curl -sf https://gentrend.ai/skill/SKILL.md -o ~/.claude/skills/gentrend/SKILL.md
```

Обновить: `git -C ~/.claude/skills/gentrend pull`.

## Ключ

1. Создай ключ в [профиле на вкладке API](https://gentrend.ai/ru/profile?tab=api). Он показывается один раз.
2. Добавь строку в `~/.zshrc` на Mac или в `~/.bashrc` на Linux:

```bash
export GENTREND_API_KEY="gt_live_…"
```

3. Открой новый терминал и запусти в нём `claude`.

С ключом можно тратить твои кредиты. Не выкладывай его, не вставляй в чат и не показывай на видео. Если ключ утёк, создай в профиле новый: старый сразу перестанет работать.

## MCP

Вместе со скилом можно подключить готовые инструменты. Ключ тот же:

```bash
claude mcp add --scope user --transport http gentrend https://gentrend.ai/api/mcp \
  --header "Authorization: Bearer $GENTREND_API_KEY"
```

## Если не работает

- **Claude не использует скил.** Открой новую сессию или начни просьбу с `/gentrend`.
- **Claude не видит ключ.** Проверь, что строка добавлена, и запусти Claude из нового терминала.
- **Не хватает кредитов.** Пополни баланс на [странице цен](https://gentrend.ai/ru/pricing).
- **Рендер идёт долго.** Обычно это от 2 до 15 минут, в зависимости от модели и длины.

В обычном чате claude.ai в браузере скил не работает: ему нужен доступ к файлам и командам на компьютере.

## Правила

Загружай только фото, видео и голоса совершеннолетних людей, которые на это согласны. Загруженные файлы открываются по ссылке и удаляются через 30 дней.

Документация API: [для людей](https://gentrend.ai/ru/developers), [для ИИ-агентов](https://gentrend.ai/api.md).

---

**English.** A Claude Code skill that generates and enhances videos and photos with [GenTrend](https://gentrend.ai): animate a photo, repeat a movement from a clip, make a character speak, create or edit a picture, upscale a video. Clone it into `~/.claude/skills/gentrend`, put your key into `GENTREND_API_KEY` and ask in plain words. Claude names the price before it starts and saves the file next to the source. Docs: https://gentrend.ai/en/developers
