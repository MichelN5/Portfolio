# Michel Naouss — Portfolio Frontend

A responsive personal portfolio built with Vue 3. The application loads project information from a Django REST API and presents it through a project gallery, individual detail pages, image galleries, source-code links, and contact shortcuts.

## Features

- Dynamic project gallery populated from an API
- Slug-based project detail pages
- Project descriptions, cover images, and screenshot galleries
- Links to project source code and deployed websites
- Responsive layouts for desktop and mobile screens
- Direct links to GitHub, Instagram, and WhatsApp

## Tech Stack

- Vue 3
- Vue Router 4
- Vuex 4
- Axios
- Sass
- Vue CLI

## Getting Started

### Prerequisites

- Node.js
- npm
- A running instance of the related Django API

### Installation

```bash
git clone https://github.com/MichelN5/Portfolio.git
cd Portfolio
npm install
```

### Run locally

```bash
npm run serve
```

The development server will print the local URL in the terminal, normally `http://localhost:8080`.

### Production build

```bash
npm run build
```

The optimized application will be generated in the `dist/` directory.

## API Configuration

The Axios base URL is configured in `src/main.js`:

```js
axios.defaults.baseURL = 'https://portfoliovue.pythonanywhere.com/'
```

For local development with the Django backend, change it to:

```js
axios.defaults.baseURL = 'http://127.0.0.1:8000/'
```

The frontend expects these endpoints:

- `GET /projects` — list all projects
- `GET /projects/<slug>` — retrieve one project
- `GET /projectimg/<slug>` — retrieve the project's image gallery

## Project Structure

```text
src/
├── router/          # Application routes
├── store/           # Vuex store
├── views/
│   ├── Main.vue     # Landing page and project gallery
│   └── Project.vue  # Project details and screenshots
├── App.vue
└── main.js          # Vue initialization and API configuration
```

## Related Repository

The API and project-management backend are available in [MichelN5/PortolioDjango](https://github.com/MichelN5/PortolioDjango).

## Author

Developed by [Michel Naouss](https://github.com/MichelN5).