# Fuiz

Host live quizzes freeely

<img src="https://gitlab.com/fuiz/website/-/raw/main/static/favicon.svg?ref_type=heads" width="128" height="128" alt="Fuiz icon">

[![License](https://img.shields.io/gitlab/license/fuiz/website?style=for-the-badge)](https://gitlab.com/fuiz/website/-/raw/main/LICENSE)

## About

The alternative to Kahoot with enhanced collaboration and problem-solving. Fuiz is a privacy-focused, open-source learning platform hosting user-generated quizzes. Instead of competition and memorization, we are committed to providing an accessible classroom tool that encourages teamwork and discussions.

## Main Instance

Website is hosted at [fuiz.org](https://fuiz.org). We will keep providing this instance for free as long as we are able to.

## Funding

Fund us at [OpenCollective](https://opencollective.com/fuiz). Your funds are invaluable.

If you cannot donate, please share the word!

## Translations

Fuiz is under heavy development so strings often keep getting changed and added. Nonetheless, if yoou want to add your translations, feel free to do so by creating a merge request adding your translation similar to [en.json](https://gitlab.com/fuiz/website/-/blob/main/messages/en.json).

## Contribution

If you want to contribute a non-trivial amount please create an issue first so we can collaborate more efficiently. At the moment I treat this repo as if I'm the solo developer. So expect stuff to be slightly janky.

## Limits

Limits are configured in [fuiz/game-backend/game/logic/src/settings.rs](https://gitlab.com/fuiz/game-backend/-/blob/main/game/logic/src/settings.rs).

## Hosting Fuiz Locally

Create a directory for fuiz and cd into it then:

### Setup Game Backend

```bash
git clone https://gitlab.com/fuiz/game-backend
cd game-backend/
```

Run the game server:

```bash
cargo run -p fuiz-server
```

Run the image storage server:

```bash
cargo run -p corkboard-server
```

### Setup Fuiz Frontend (Website)

Follow up the instructions at [fuiz/website](https://gitlab.com/fuiz/website).
