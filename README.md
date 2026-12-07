# WFC-BOT-TEST

Repo kerja untuk project bot (dari teman). Public.

## Setup

```bash
git clone https://github.com/Kafeel98/WFC-BOT-TEST.git
cd WFC-BOT-TEST
```

Kalau project-nya Node.js:

```bash
npm install
cp .env.example .env   # lalu isi kredensial
```

## Aturan repo

- Jangan commit `.env`, token, API key, atau file sesi (`auth_info/`, `sessions/`).
- `.gitignore` sudah menutup itu — cek `git status` sebelum commit.
- Branch utama: `main`.
