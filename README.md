# Dovie's Mods Shared

Shared standards, design and tooling for personal Mods projects. Optimize noticeable latency and idle work, not measurement noise.

Consume an exact Git revision as `@doview/mods-shared`. No remote runtime assets. Theme colors match GitHub VS Code theme 6.3.5 (MIT), https://github.com/primer/github-vscode-theme.

`standards/` owns rules; `design/` owns semantic theme tokens and shared brand assets; `tooling/` enforces rules; `templates/` provides starting points. Browser business logic belongs in the consuming application.

**Soft Compass** is the shared DovieW / LifeOps icon for personal Mods apps. Copy the [1024 × 1024 master](design/brand/lifeops-soft-compass.png) into the consuming project and export the icon sizes its platform needs. Preserve the GitHub Dark Default modal circle, its border, and the transparent space around it.

Run `npm test`. Upgrade shared dependencies deliberately.
