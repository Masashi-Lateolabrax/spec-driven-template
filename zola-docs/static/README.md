# Spec-driven Template

A spec-driven development template to capture product vision and requirements before coding, built with Zola. Clone and tailor to your project.

## How to use

1. Clone this template (or copy the entire `spec-driven-template/` directory).
2. Update `config.toml` (`title`, `description`, `base_url`) for your project.
3. Edit `content/spec/Doc_Guideline.md` with your rules.

## How to install Zola

- Install according to [Zola Install](https://www.getzola.org/documentation/getting-started/installation/)

## How to build

```
# dev server (run inside zola-docs)
zola serve

# build
zola build --output-dir ../out/site
```
