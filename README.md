# figma-to-verstka

Pixel-perfect верстка из Figma в React / Next / Astro / Vue для Claude Code.

Тонкий wrapper вокруг официального скилла Figma `figma:figma-implement-design`:
инжектит профиль проекта, вызывает Figma's skill, рефайнит вывод под conventions
проекта (paths, shadcn, lucide, assets), верифицирует через Playwright + pixelmatch.

```
[Figma URL] ──▶ figma:figma-implement-design ──▶ post-refinement ──▶ Playwright + diff ──▶ <Name>.tsx
                       (official Figma skill)        (paths, lucide,    (visual verify)
                                                      shadcn, assets)
```

## Что нужно

| Требование | Зачем |
|---|---|
| **Claude Code** (CLI / VSCode extension) | host для skill'а |
| **Claude Pro/Team** или API ключ | LLM выполняющий skill |
| **Figma Pro/Org seat** с Dev access | даёт `plugin:figma:figma` HTTP MCP и `figma:figma-implement-design` skill |
| **Node.js ≥ 20** | для скриптов skill'а |
| **pnpm** (preferred) / npm / yarn / bun | package manager в твоём проекте |

## Установка skill'а

### Вариант A — git clone

```bash
git clone https://github.com/<owner>/figma-to-verstka ~/.claude/skills/figma-to-verstka
```

(Windows: `C:\Users\<name>\.claude\skills\figma-to-verstka\`)

### Вариант B — zip

Распаковать архив в `~/.claude/skills/`. Должна получиться папка
`~/.claude/skills/figma-to-verstka/` с файлом `SKILL.md` внутри.

### Проверить что skill подхватился

В Claude Code в диалоге написать `/skills` или попросить «list available skills».
В списке должен быть `figma-to-verstka`. Если нет — рестартануть Claude Code.

## Одноразовая настройка после установки

1. **Authenticate Figma MCP** (один раз на машину):

   В Claude Code:
   ```
   /mcp
   ```
   Найти `plugin:figma:figma`, нажать authenticate, войти в Figma в браузере.

   После этого появится skill `figma:figma-implement-design` (его поставляет Figma).

2. **Playwright MCP** — нужен для visual verification phase:

   В каждом проекте, где планируешь верстать:
   ```bash
   claude mcp add -s project playwright -- npx -y @playwright/mcp@latest
   ```

   Это создаст `.mcp.json` в проекте. Также добавь в `.claude/settings.local.json`:
   ```json
   { "enabledMcpjsonServers": ["playwright"] }
   ```

## Per-project bootstrap

Из корня React/Next/Astro/Vue проекта:

```bash
node ~/.claude/skills/figma-to-verstka/scripts/ensure-prereqs.mjs --cwd . --auto-fix
pnpm add -D pixelmatch pngjs sharp
```

Эти команды:

- Выставляют `MAX_MCP_OUTPUT_TOKENS=100000` в `.claude/settings.local.json`
- Копируют `scripts/diff.mjs` и `scripts/validate-no-baked-ui.mjs` в твой `scripts/`
- Регистрируют `pnpm diff` script в `package.json`
- Устанавливают deps для pixel diff'а (`pixelmatch + pngjs + sharp`)

## Использование

Натуральным языком в Claude Code:

```
свёрстай Header из figma https://www.figma.com/design/.../?node-id=1716-5211
```

или

```
figma to react: <URL фрейма>
```

Skill сам:

1. Прогонит profile-project (определит твой стек)
2. Соберёт augmented prompt и вызовет `figma:figma-implement-design`
3. Применит post-refinement (paths под feature-based, lucide вместо inline SVG,
   shadcn где уместно, скачает assets с content-sniffing)
4. Запустит typecheck + lint, починит до зелёного
5. Стартанёт `pnpm dev`, через Playwright возьмёт screenshot, прогонит diff против
   Figma reference
6. Если diff > target (default 5%) — применит P1-P8 polish patches
7. Сложит финальные artifacts в `src/components/<Name>/__visual-tests__/`

## Best results — рекомендуемый стек

Skill адаптивен (React/Next/Astro/Vue/SvelteKit + Tailwind v3/v4 / shadcn / mui /
mantine / lucide / heroicons), но **проверено на**:

- Vite + React 19 + TypeScript
- Tailwind v4 (`@tailwindcss/vite`) — fractional spacing (`w-4.5` = 18px) даёт
  лучший pixel-perfect
- shadcn/ui (Nova preset) + lucide-react
- pnpm

Если стартуешь с пустого React-проекта — рецепт скаффолда:

```bash
mkdir my-figma-project && cd my-figma-project
pnpm create vite . --template react-ts
pnpm install
pnpm add tailwindcss @tailwindcss/vite tw-animate-css
pnpm dlx shadcn@latest init -t vite -p nova -y
pnpm dlx shadcn@latest add button input card label dialog -y
```

Затем настроить path alias `@/` → `src/` в `vite.config.ts`, `tsconfig.json`,
`tsconfig.app.json` (см. shadcn docs).

## Что внутри

```
figma-to-verstka/
├── SKILL.md                          # entry point, читается Claude Code
├── README.md                         # этот файл
├── reference/
│   ├── post-refinement.md            # augmented prompt + правила пост-обработки
│   ├── known-pitfalls.md             # каталог 14 проблем из реальных запусков
│   ├── phase-3.5-polish.md           # P1-P8 polish patches
│   ├── profile-schema.md             # JSON schema для profile.json
│   ├── supported-stacks.md           # матрица поддерживаемых стеков
│   └── claude-md-templates/          # 4 шаблона CLAUDE.md по стеку
├── scripts/
│   ├── profile-project.mjs           # детект стека → profile.json
│   ├── ensure-prereqs.mjs            # Phase 0 проверка + auto-fix
│   ├── diff.mjs                      # pixel diff (pixelmatch + sharp + alpha-flatten)
│   └── validate-no-baked-ui.mjs      # hard validator против UI-as-PNG регрессий
└── templates/
    ├── App.tsx.tmpl
    ├── preview-page.next-app.tmpl
    └── preview-page.astro.tmpl
```

## Troubleshooting

| Проблема | Решение |
|---|---|
| Skill не появляется в `/skills` | Перепроверь путь `~/.claude/skills/figma-to-verstka/SKILL.md`, рестартани Claude Code |
| `figma:figma-implement-design` not available | `/mcp` → authenticate `plugin:figma:figma`. Нужен Figma Pro seat |
| `pnpm dev` падает с port conflict | `npx kill-port 5173 5174 5175 5176` перед запуском |
| diff > 30% после полного прохода | Скорее всего custom font не загружен. Положи woff2 в `public/fonts/` или прими ~10% floor с system fallback |
| Иконки рендерятся как чёрные квадраты | Asset был SVG bytes под `.png` URL'ом. См. `known-pitfalls.md` #11 — content-sniff обязателен |
| Chip оказался под фотом, должен быть над | Z-order не выставлен явно. См. `known-pitfalls.md` #12 — нужны явные `z-N` classes |
| Белый прямоугольник вместо blended иллюстрации | Не применился `mix-blend-*`. См. `known-pitfalls.md` #10 |

Полный каталог проблем — `reference/known-pitfalls.md`.

## Что НЕ требуется

- ❌ ImageMagick / ffmpeg / Python — diff чисто в JS
- ❌ `figma-mcp-go` (community plugin) — устарел, его сериализатор теряет
  effects/gradients
- ❌ Custom fonts заранее — нужны только если в твоём Figma файле они
  используются. Иначе skill справится с fallback'ом
- ❌ Дизайнерские правки в Figma — skill не модифицирует исходный файл

## Architecture

```
┌─ Layer 1: figma:figma-implement-design (Figma's official) ───────┐
│  Returns ready React+Tailwind JSX with effects/masks/overlays/   │
│  gradients/IMAGE assets (localhost: URLs).                       │
│  Maintained by Figma team — не нужно поддерживать самим.         │
└──────────────────────┬───────────────────────────────────────────┘
                       │ called with augmented prompt
                       ▼
┌─ Layer 2: figma-to-verstka (этот skill) ─────────────────────────┐
│  • profile.json injection (stack, shadcn, icons, paths, fonts)   │
│  • IMPORTANT rules (TEXT для i18n, UI как HTML, effects через    │
│    Tailwind, masks/overlays через z-index, blend modes,          │
│    asset content-sniffing, mobile-first responsive)              │
│  • Post-refinement: paths, lucide, shadcn, asset download        │
│  • Verification: pnpm tsc + lint + dev + Playwright + diff       │
│  • Polish patches (P1-P8) если diff > target                     │
│  • Cleanup, npx kill-port                                        │
└──────────────────────────────────────────────────────────────────┘
```

## License

MIT (или какой укажет maintainer)
