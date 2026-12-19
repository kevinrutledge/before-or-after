# Before or After

<div align="center">
  <img src="packages/react-frontend/public/assets/logo.svg" alt="Before or After Logo" width="300"/>
  <br/><br/>
  <a href="https://github.com/kevinrutledge/before-or-after/actions/workflows/ci.yml">
    <img src="https://github.com/kevinrutledge/before-or-after/actions/workflows/ci.yml/badge.svg" alt="CI Status">
  </a>
  <a href="https://codecov.io/gh/kevinrutledge/before-or-after">
    <img src="https://codecov.io/gh/kevinrutledge/before-or-after/branch/main/graph/badge.svg" alt="Coverage">
  </a>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Node.js-18+-339933?style=flat&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat&logo=mongodb&logoColor=white" alt="MongoDB">
  <br/><br/>
</div>

Full-stack chronological trivia web app built with React 19, Vite, Express,
MongoDB, and AWS S3. Players place cultural artifacts (albums, films, artworks,
and historical milestones) before or after a reference item in short timed
rounds, backed by JWT authentication, a global leaderboard, and an admin
card/media dashboard.

## Architecture

- **Frontend (`packages/react-frontend`):** React 19, Vite 6, React Router 7,
  TanStack Query, styled-components, Jest + React Testing Library, and Cypress
  end to end specs.
- **Backend (`packages/express-backend`):** Express REST API, MongoDB
  (Mongoose), bcrypt + JWT auth, three-stage email password reset, and Sharp
  image processing to AWS S3.
- **CI (`.github/workflows/ci.yml`):** ESLint, Vite production build, backend
  and frontend Jest suites with coverage, and CodeQL analysis across Node 18,
  20, and 22.

## Local Development

```bash
npm ci
cp .env.example .env
npm run dev
```

Verification gates:

```bash
npm run lint
npm test
npm run build
```

## UI Prototype

- **Interactive Prototype:**
  [View on Figma](https://www.figma.com/proto/v4K4uROCk5V6D3lIy1unw6/Before-or-After?node-id=3-2&starting-point-node-id=3%3A2)
- **Design Files:**
  [Edit on Figma](https://www.figma.com/design/v4K4uROCk5V6D3lIy1unw6/Before-or-After?node-id=0-1&p=f&t=VboCxAU2Dn4LSKNw-0)

## Team

Built over five weeks by five Cal Poly San Luis Obispo students (The Merge
Masters). This public repository is a sanitized, history-cleaned release of the
project with test fixtures and environment defaults decoupled from original
student credentials:

- [Kevin Rutledge](https://www.linkedin.com/in/kevin-s-rutledge) — Full-stack
  lead
- [Sean Griffin](https://www.linkedin.com/in/sean-griffin-9855b126b/) — Software
  developer
- [Yenny Ma](https://www.linkedin.com/in/yenny-ma/) — Software developer
- [Venkata Ande](https://www.linkedin.com/in/venkata-g-ande-1b2057334/) —
  Software developer
- [Thomas Hagos](https://www.linkedin.com/in/thomashagos/) — Software developer

## Documentation

- [Getting Started](docs/getting-started.md)
- [Developer Guide](docs/developer-guide.md)
- [Test Coverage](docs/test-coverage.md)
- [Data Model](docs/data-model.puml)
- [Contributing Guidelines](docs/CONTRIBUTING.md)
- [Authentication Flows](docs/README.md)

## License

MIT. See [LICENSE](LICENSE).
