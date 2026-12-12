---
name: Ghost (Handlebars themes) design rules
description: Ghost (Handlebars themes) design edit rules. Use when editing Ghost source from Design Mode or for design changes in that stack.
trigger: manual
---
# Ghost (Handlebars themes): Design Mode edit rules

Ghost theme. Templates are Handlebars: default.hbs is the layout, index.hbs/post.hbs/page.hbs the contexts, partials in partials/ ({{> name}}).
Change classes in the markup; keep {{#foreach}}, {{#is}}, {{asset}} and {{ghost_head}}/{{ghost_foot}} intact.
Posts, pages and site settings are content: edit them in Ghost Admin. Custom theme settings go in package.json config.custom.
