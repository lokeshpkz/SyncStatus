# SyncStatus

**Node.js & Express Ban Status Checker API**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933.svg)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4-000000.svg)](https://expressjs.com/)

SyncStatus (`ff-ban-check`) is a Node.js and Express REST API that fetches player data and checks Garena Free Fire account ban status by UID using `axios` and `puppeteer`.

> **Disclaimer:** Provided for educational and research purposes only.

---

## Features

- **UID Ban Lookup**: Combines player nickname/metadata lookup (`services/fetchPlayerData.js`) with ban status retrieval (`services/fetchBanStatus.js`).
- **Clear Error Handling**: Returns `400` for missing `uid` and `404` when a player ID is not found.
- **Vercel Ready**: Includes `vercel.json` configuration.

---

## Requirements

- Node.js 18+
- npm 9+
- Dependencies: `express`, `axios`, `puppeteer`

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/lokeshpkz/SyncStatus.git
   cd SyncStatus
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the server**
   ```bash
   node server.js
   ```
   The server listens on `http://localhost:5000`.

---

## API Endpoints

### Root Info
`GET /`
- Returns API status message.

### Check Ban Status
`GET /check?uid=<player_uid>`

| Parameter | Required | Description |
| --- | --- | --- |
| `uid` | Yes | Target player UID |

---

## Contributing & Security

- Review [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Report security issues privately via [SECURITY.md](SECURITY.md).

## License

Licensed under the [MIT License](LICENSE).
