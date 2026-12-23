# Скил GenTrend для Claude Code

Учит Claude делать и улучшать видео и фото через [GenTrend](https://gentrend.ai): оживить фото, повторить движение из клипа, сделать ролик по описанию, поправить картинку, поднять качество видео.

## Установка

```bash
git clone https://github.com/atljh/gentrend-skill ~/.claude/skills/gentrend
```

Без git то же самое:

```bash
mkdir -p ~/.claude/skills/gentrend
curl -sf https://gentrend.ai/skill/SKILL.md -o ~/.claude/skills/gentrend/SKILL.md
```

## Ключ

1. Создай ключ в [профиле](https://gentrend.ai/ru/profile?tab=api).
2. Добавь строку в `~/.zshrc` на Mac или в `~/.bashrc` на Linux и открой новый терминал:

```bash
export GENTREND_API_KEY="gt_live_…"
```

С ключом можно тратить твои кредиты. Не выкладывай его и не показывай на видео.

## Как пользоваться

Открой Claude Code в папке с фото и попроси обычными словами: «сделай видео из этого фото на 5 секунд, персонаж машет рукой». Claude назовёт цену, дождётся согласия и сохранит ролик рядом с фото.

## MCP

Если удобнее готовые инструменты:

```bash
claude mcp add --scope user --transport http gentrend https://gentrend.ai/api/mcp \
  --header "Authorization: Bearer $GENTREND_API_KEY"
```

Документация: https://gentrend.ai/ru/developers

---

**English:** a Claude Code skill for generating and enhancing videos and photos with GenTrend. Clone it into `~/.claude/skills/gentrend`, put your key into `GENTREND_API_KEY`, and ask Claude in plain words. Docs: https://gentrend.ai/en/developers
