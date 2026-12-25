# Angular Example

A small Angular application created with Angular CLI. The project is intended as a simple starting point for experimenting with Angular components, routing, styling, and tests.

## Tech stack

- Angular 17
- TypeScript 5.2
- RxJS 7.8
- Jasmine and Karma for unit tests

## Prerequisites

- Node.js 18.13 or newer
- npm

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/prafullkherde/angular-example.git
   cd angular-example/angular-basic
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm start
   ```

   Open <http://localhost:4200/> in your browser. The application reloads automatically when source files change.

## Available commands

Run these commands from `angular-basic/`:

| Command | Description |
| --- | --- |
| `npm start` | Start the development server |
| `npm run build` | Create a production build in `dist/angular-basic` |
| `npm run watch` | Build continuously using the development configuration |
| `npm test` | Run the unit tests with Karma |
| `npm run ng -- generate component name` | Generate an Angular component with the CLI |

## Project structure

```text
angular-example/
└── angular-basic/
    ├── src/
    │   ├── app/             # Root component, routes, and application config
    │   ├── assets/          # Static application assets
    │   ├── index.html       # Application entry HTML
    │   └── main.ts          # Angular bootstrap entry point
    ├── angular.json         # Angular CLI workspace configuration
    ├── package.json         # Scripts and dependencies
    └── tsconfig*.json       # TypeScript configuration
```

## Development notes

The application uses Angular standalone components and the Angular CLI workspace configuration in `angular-basic/angular.json`. Add new application code under `angular-basic/src/` and keep generated build output and dependencies out of version control.

## Further reading

- [Angular documentation](https://angular.dev/)
- [Angular CLI overview](https://angular.dev/tools/cli)
- [Angular CLI command reference](https://angular.dev/cli)
