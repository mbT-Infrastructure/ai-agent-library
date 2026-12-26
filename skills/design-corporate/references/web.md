# Web (Svelte / `@material/web`)

## Setup

```bash
npm install @material/web
```

`+layout.svelte` — import the tokens once and initialise the theme store:

```svelte
<script>
    import '@corporate-design/tokens.css';
    import { initTheme } from '@corporate-design/theme.ts';
    initTheme();
</script>

<slot />
```

No flash of light theme — inline script at the end of `<head>` in `app.html`:

```html
<script>
    const t = localStorage.getItem("cd-theme");
    document.documentElement.dataset.theme =
        t === "dark" || (!t && matchMedia("(prefers-color-scheme: dark)").matches)
            ? "dark"
            : "light";
</script>
```

## Recipes

```svelte
<script lang="ts">
    import '@material/web/button/filled-button.js';
    import '@material/web/button/text-button.js';
    import '@material/web/labs/card/elevated-card.js';
    import '@material/web/textfield/outlined-text-field.js';
    import { theme, toggleTheme } from '@corporate-design/theme.ts';
</script>

<!-- why: primary is the black action color; orange is reserved for the CTA -->
<md-filled-button>Save</md-filled-button>
<!-- why: low-emphasis action stays on-surface, never orange -->
<md-text-button>Cancel</md-text-button>
<!-- why: the one orange CTA — tertiary container, black on-tertiary label -->
<md-filled-button class="cta">Continue</md-filled-button>
<!-- Elevated card structure uses surface-container-highest; body content uses surface. -->
<md-elevated-card class="card">
    <div class="content">
        <h2 class="card-title">Title</h2>
        <p class="card-body">Supporting text.</p>
    </div>
</md-elevated-card>
<!-- why: outlined field; @material/web reads the outline and surface tokens itself -->
<md-outlined-text-field label="Email" type="email"></md-outlined-text-field>
<!-- why: tinted container + dark text; warning is amber, never orange -->
<span class="badge success">Online</span> <span class="badge warning">Degraded</span> <span class="badge error">Failed</span> <span class="badge info">Info</span>
<!-- why: active nav is one of orange's three jobs; black text on orange -->
<a href="/" class="nav-item" aria-current="page">Home</a>
<a href="/reports" class="nav-item">Reports</a>
<!-- why: the store persists data-theme; the label follows the live state -->
<button class="theme-toggle" onclick={toggleTheme}>{$theme === 'light' ? 'Dark mode' : 'Light mode'}</button>
<style>
    .cta {
        --md-filled-button-container-color: var(--md-sys-color-tertiary);
        --md-filled-button-label-text-color: var(--md-sys-color-on-tertiary);
        --md-filled-button-hover-label-text-color: var(--md-sys-color-on-tertiary);
        --md-filled-button-focus-label-text-color: var(--md-sys-color-on-tertiary);
        --md-filled-button-pressed-label-text-color: var(--md-sys-color-on-tertiary);
    }
    .card { padding: 16px; --md-elevated-card-container-color: var(--md-sys-color-surface-container-highest); }
    .content { background: var(--md-sys-color-surface); }
    .card-title { font: var(--md-sys-typescale-title-medium); color: var(--md-sys-color-on-surface); }
    .card-body { font: var(--md-sys-typescale-body-medium); color: var(--md-sys-color-on-surface-variant); }
    .badge { padding: 2px 10px; border-radius: var(--md-sys-shape-corner-full); font: var(--md-sys-typescale-label-small); }
    .success { background: var(--cd-success-container); color: var(--cd-on-success-container); }
    .warning { background: var(--cd-warning-container); color: var(--cd-on-warning-container); }
    .error { background: var(--md-sys-color-error-container); color: var(--md-sys-color-on-error-container); }
    .info { background: var(--cd-info-container); color: var(--cd-on-info-container); }
    .nav-item { padding: 8px 12px; border-radius: var(--md-sys-shape-corner-full); color: var(--md-sys-color-on-surface-variant); text-decoration: none; }
    .nav-item[aria-current="page"] { background: var(--md-sys-color-tertiary); color: var(--md-sys-color-on-tertiary); }
    .theme-toggle { border: 0; background: none; color: var(--md-sys-color-primary); cursor: pointer; }
</style>
```
