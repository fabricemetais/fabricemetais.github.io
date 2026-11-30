# Hints

Callout blocks for notes, warnings, and other contextual messages. Also supports standard GitHub markdown alerts.

## Syntax

```tpl
{{%/* hint [info|success|warning|danger] */%}}
Markdown content
{{%/* /hint */%}}
```

Or using markdown alerts

```markdown
> [!NOTE|TIP|IMPORTANT|WARNING|CAUTION]
> Markdown content
```

## Example

> [!NOTE]
> **Default hint**  
> Without a specified type.

> [!NOTE]
> **Info**  
> Use for supplementary information that helps the reader.

> [!TIP]
> **Success**  
> Use to highlight a recommended approach or positive outcome.

> [!WARNING]
> **Warning**  
> Use for important caveats or potential issues.

> [!CAUTION]
> **Danger**  
> Use for critical warnings about breaking changes or data loss.

## Markdown Alerts

Standard GitHub markdown alert syntax is also supported:

> [!TIP]
> Set `disablePathToLower = true` in your config to preserve URL casing.

> [!IMPORTANT]
> The `unsafe = true` goldmark setting is required for Mermaid and KaTeX shortcodes.

> [!WARNING]
> Service worker support is experimental and may change in future releases.

> [!CAUTION]
> Enabling `BookPortableLinks = 'error'` will fail the build if any markdown link targets are missing.
