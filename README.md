# AI Wedding Studio

`ai-wedding-studio` is an OpenClaw skill for producing cohesive AI wedding-photo packages instead of disconnected single-image prompts.

It helps turn a couple's rough idea, template choice, or custom concept into a structured wedding-photo package with:

- a clear package identity
- consistent subjects and wardrobe
- coherent scene and lighting
- a reusable base prompt
- a negative prompt
- an 8-shot prompt set

The skill is designed for wedding-photo and couple-portrait workflows where consistency matters more than novelty.

## What It Does

- Recommends wedding-photo templates for users who want inspiration
- Builds custom wedding-photo packages from user ideas
- Preserves package coherence when scene, wardrobe, or lens style changes
- Encourages identity consistency when reference photos are involved
- Supports Chinese, English, and bilingual workflows

## Modes

### 1. Direct Generation Mode

Use this when the runtime can read user reference images and generate images directly.

### 2. Template Mode

Use this when the user wants a fast and stable result from an existing package.

### 3. Custom Mode

Use this when the user already has a specific concept and wants a refined package.

## Repository Structure

```text
assets/packages/      Package templates in YAML
references/           Workflow, schema, and quality guidance
scripts/              Helper scripts
SKILL.md              Main skill instructions
```

## Included Templates

Current example packages:

- `dali-sunrise`
- `maldives-sunset`
- `chinese-xiuhe-studio`

## Helper Script

The repository includes a small renderer that converts a package template into a standard prompt package.

List templates:

```bash
python3 scripts/build_package_prompt.py --list
```

Render a package:

```bash
python3 scripts/build_package_prompt.py dali-sunrise
```

Render a package with overrides:

```bash
python3 scripts/build_package_prompt.py dali-sunrise \
  --set location.city=三亚 \
  --set scene_type=beach
```

## Requirements

- Python 3.10+
- `PyYAML`

Install dependency:

```bash
pip install pyyaml
```

## Safety Notes

This skill is intended for consensual wedding-photo and couple-portrait creation.

It should not be used for:

- deceptive identity-based image generation
- non-consensual or misleading wedding imagery
- underage romantic or sexualized content

## Publishing Notes

Before making this repository public, review:

- `assets/` for any media or references you do not have the right to share
- `references/` for private notes or client-specific information
- `scripts/` for local paths, API keys, or machine-specific assumptions

## License

This project is released under the MIT License. See `LICENSE` for details.
