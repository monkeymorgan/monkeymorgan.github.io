# monkeymorgan.github.io

Personal landing page — links out to small projects, one card each.

**Live:** <https://monkeymorgan.github.io/>

Single `index.html`, no build step. GitHub serves it automatically because the
repo is named `<username>.github.io` — no Pages settings to touch.

## Adding a project

Edit the `PROJECTS` array near the bottom of `index.html`:

```js
{
  emoji: '🚀',
  name: 'Project Name',
  tag: 'web app',
  desc: 'One or two plain sentences about what it does.',
  demo: 'https://monkeymorgan.github.io/project-repo/',
  repo: 'https://github.com/monkeymorgan/project-repo'
}
```

Push to `main` and it's live within about a minute.
