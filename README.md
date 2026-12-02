# PhotoPortfolio

## Description

Project created as final assignment for FE Academy course.

The app is a photo portfolio that dynamically loads images (metadata, previews and full-size photos) and lets the user browse them in a tile gallery, filter them by tags and open details in a dialog.

The hosted version uses the [picsum.photos](https://picsum.photos) API to mock images. A production setup would be integrated with images hosted on AWS S3, with metadata stored in DynamoDB.

### How mocking works

- The API contract is defined in `api/openapi.yaml` (`GET /images/metadata`).
- [Orval](https://orval.dev) generates types, Angular services and [MSW](https://mswjs.io) handlers from it into `src/app/api/generated` (git-ignored, regenerated before start/build/test/lint).
- MSW intercepts HTTP requests in the browser through a **Service Worker** (`public/mockServiceWorker.js`), so the Angular app talks to `/api` as if a real backend existed.
- Handlers live in `src/mocks` (`handlers.ts`, `images.data.ts` with 50 generated entries and thumbhashes). Image URLs point to picsum.photos.
- Mocking is enabled via `useMocks` in `src/environments/environment.ts` (see `src/mocks/enable-mocking.ts`). Production builds swap in `enable-mocking.prod.ts`, so MSW is not bundled; the GitHub Pages build uses its own configuration.

## Link to app

https://radek113.github.io/FE-Academy/

## How to run locally

Requirements: Node.js 24 and npm 11.

```bash
npm install
npm start        # dev server with MSW mocks, http://localhost:4200/
```

Other commands:

```bash
npm run build         # production build
npm test              # unit tests (Vitest)
npm run lint          # ESLint (angular-eslint)
npm run format:check  # Prettier check
npm run api:generate  # regenerate API client and mocks from openapi.yaml
```

## Used technologies

- Angular 22 (standalone components, signals), TypeScript, RxJS
- Angular Material + CDK (components, dialog)
- Tailwind CSS 4 and SCSS
- Transloco (i18n: English / Polish, scoped translations)
- OpenAPI + Orval (generated API client and types)
- MSW (Mock Service Worker) with `@faker-js/faker` for mocked API
- ThumbHash (blurred image placeholders while loading)
- Vitest + jsdom (unit tests)
- ESLint (angular-eslint, typescript-eslint), Prettier, Husky + lint-staged
- GitHub Actions + GitHub Pages (deployment)

## Information used from course

- **CSS** – SCSS component styles, Tailwind, light/dark theme
- **Linters, unit tests and good practices** – ESLint, Prettier, Husky pre-commit hooks, Vitest specs next to components and services
- **API communication** – `HttpClient`, base URL interceptor, OpenAPI-generated services, service-worker based mocking
- **Using components** – reusable standalone components (header, footer, photo tile, filter, dialog, empty state) built on Angular Material
