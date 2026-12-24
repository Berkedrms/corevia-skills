<img src="docs/corevia/cover.svg" width="100%" alt="Corevia Skills: 1,259 squares, one per skill, with the matches for react lit up">

Someone has usually solved it before. This is my searchable shelf of 1,259 skills for AI coding assistants, so a new topic starts from a working playbook instead of a blank prompt.

<sub>Built on [Antigravity Awesome Skills](https://github.com/sickn33/agentic-awesome-skills) by sickn33 and contributors · MIT · part of the [Corevia toolkit](https://github.com/Berkedrms)</sub>

![Searching the skill browser for accessibility and opening a skill](docs/corevia/browse.gif)

## Search in the browser

```bash
git clone https://github.com/Berkedrms/corevia-skills.git
cd corevia-skills
npm install
npm run app:install
npm run app:dev
```

Open the address it prints. On Windows you can double-click `START_APP.bat` instead. You need Node.js.

## Use a skill

A skill is a folder with a `SKILL.md` inside. Copy the one you want to where your assistant looks for skills:

```bash
mkdir -p ~/.claude/skills
cp -r skills/accessibility-compliance-accessibility-audit ~/.claude/skills/
```

Then mention it: *"Use the accessibility audit skill on the checkout page."*

> [!TIP]
> Copy the few you need, not all of them. An assistant that has to choose between a thousand skills chooses worse.

## Before you trust one

These skills come from many authors. Each one carries a risk label in its header, and some contain security testing steps meant only for systems you are allowed to test. Read the `SKILL.md` before you use it, as you would with any script from the internet.

## Find your way

- [CATALOG.md](CATALOG.md) lists every skill
- [Bundles](docs/users/bundles.md) groups them by role
- [Workflows](docs/users/workflows.md) puts several skills in order for one goal
- [Getting started](docs/users/getting-started.md) covers the other assistants

## Credits

Corevia Skills stands on [Antigravity Awesome Skills](https://github.com/sickn33/agentic-awesome-skills) by sickn33 and contributors. The core work is theirs and their license applies: see [LICENSE](LICENSE). The original documentation is kept word for word in [UPSTREAM.md](UPSTREAM.md).

I maintain this edition, including the cover, the guide on this page and its place in the Corevia toolkit.

## Türkçe

Yapay zekâ kodlama asistanları için 1.259 hazır yetenek. Yeni bir konuya başlarken çalışan bir örnek bulmak için kullanıyorum. Tarayıcıda arayıp istediğini kopyalayabilirsin; hepsini değil, yalnızca gerekenleri kurmanı öneririm.

---

**Corevia toolkit:** [Studio](https://github.com/Berkedrms/corevia-studio) · [Agents](https://github.com/Berkedrms/corevia-agents) · **Skills** · [Library](https://github.com/Berkedrms/corevia-library) · [Dev Team](https://github.com/Berkedrms/corevia-dev-team) · [Code Kit](https://github.com/Berkedrms/corevia-code-kit) · [Game Studio](https://github.com/Berkedrms/corevia-game-studio) · [Godot](https://github.com/Berkedrms/corevia-godot) · [Image Lab](https://github.com/Berkedrms/corevia-image-lab) · [Office 3D](https://github.com/Berkedrms/corevia-office-3d) · [Screen](https://github.com/Berkedrms/corevia-screen)

Made by [Berke Durmuş](https://github.com/Berkedrms) in İstanbul · [LinkedIn](https://www.linkedin.com/in/berke-durmus)
