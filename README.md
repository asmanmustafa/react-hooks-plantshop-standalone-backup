# Plantshop — React + Vite Lab

A React + Vite implementation of the Moringa **Plantshop** lab. Plantsy is the
admin side of a plant store: the styling and layout are provided, and this project
adds data fetching, form submission, stock status, and search.

The app talks to a `json-server` backend on **http://localhost:6001**.

## Features

1. **View all plants** — `GET /plants` on mount, then render a `PlantCard` for
   each plant.
2. **Add a plant** — a controlled form sends `POST /plants` and appends the new
   plant returned by the API.
3. **Mark a plant sold out** — toggles a card between **In Stock** and
   **Out of Stock**. This state is intentionally local and does not persist.
4. **Search plants** — a controlled search input filters plants by name using a
   case-insensitive substring match.

---

## Task 1: Define the Problem

### The challenge

The frontend is not connected to the backend. The plant data currently has to be
hardcoded, and there is no way for an administrator to add a plant or update its
availability from the page. The app needs to fetch the collection from the API,
send new plants to the API, and give the user a way to narrow the list.

### User stories

1. As a user, I want to see all plants on page load so that I know what is in the
   shop.
2. As a user, I want to add a plant through the form so that new stock appears on
   the page and is saved to the backend.
3. As a user, I want to mark a plant as sold out so that I can see its current
   availability at a glance.
4. As a user, I want to search for plants by name so that I can find a specific
   plant quickly.

### Scope

In scope:

- `GET /plants` when `PlantPage` mounts.
- `POST /plants` from the new-plant form.
- Local, non-persisting stock status per card.
- Case-insensitive search by plant name.

Out of scope:

- Persisting stock status to the backend.
- Authentication, image uploads, editing, and deleting plants.
- A hosted backend or production deployment.

---

## Task 2: Determine the Design

### Component hierarchy

```text
App
├── Header
└── PlantPage
    ├── NewPlantForm
    ├── Search
    └── PlantList
        └── PlantCard (one per plant)
```

### State ownership

| State | Owner | Purpose |
| --- | --- | --- |
| `plants` | `PlantPage` | The collection loaded from the API plus newly created plants |
| `searchTerm` | `PlantPage` | The current search query |
| `formData` | `NewPlantForm` | Controlled `name`, `image`, and `price` fields |
| `inStock` | `PlantCard` | Local, non-persisting stock status for one plant |

### Data flow

1. **Load** — `PlantPage` calls `fetch(API_URL)` inside `useEffect` with an empty
   dependency array, then stores the response in `plants`.
2. **Add** — `NewPlantForm` keeps its own controlled fields, submits with
   `onSubmit`, posts JSON to `/plants`, receives the created plant, calls
   `onAddPlant`, and resets the fields. `PlantPage` appends it to `plants`.
3. **Stock** — `PlantCard` owns an `inStock` boolean. Clicking the button toggles
   the label between **In Stock** and **Out of Stock**. A page refresh resets it,
   which matches the non-persisting requirement.
4. **Search** — the `Search` input updates `searchTerm`; `PlantPage` filters
   `plants` with `plant.name.toLowerCase().includes(searchTerm.toLowerCase())`.

### API contract

| Method | Endpoint | Body | Purpose |
| --- | --- | --- | --- |
| `GET` | `http://localhost:6001/plants` | — | Load all plants |
| `POST` | `http://localhost:6001/plants` | `{ name, image, price }` | Create a plant |

Example body:

```json
{
  "name": "Aloe",
  "image": "./images/aloe.jpg",
  "price": 15.99
}
```

### Why this design

- `PlantPage` is the closest common owner of the fetched collection and search
  term, so the filtered list is derived from one source of truth.
- `NewPlantForm` keeps its own controlled fields, which keeps `PlantPage` focused
  on the collection.
- `PlantCard` owns the temporary stock state because it is the only component
  that reads or changes it, and the state must not persist.
- The search is a pure derivation of `plants` and `searchTerm`, so adding a plant
  is immediately reflected in the filtered results.

---

## Task 3: Develop, Test, and Refine the Code

### Project structure

```text
plantshop/
├── public/
│   └── images/               # Plant photos used by db.json
├── src/
│   ├── __tests__/
│   │   ├── test_suites/
│   │   │   ├── AllPlants.test.jsx
│   │   │   ├── CreatePlant.test.jsx
│   │   │   ├── InStock.test.jsx
│   │   │   └── SearchPlants.test.jsx
│   │   ├── App.test.jsx
│   │   └── setup.jsx
│   ├── components/
│   │   ├── App.jsx
│   │   ├── Header.jsx
│   │   ├── NewPlantForm.jsx
│   │   ├── PlantCard.jsx
│   │   ├── PlantList.jsx
│   │   ├── PlantPage.jsx
│   │   └── Search.jsx
│   ├── index.css
│   └── main.jsx
├── db.json                   # json-server data
├── index.html
├── package.json
└── vite.config.js
```

### Implementation highlights

- **Fetch on mount** with `useEffect(..., [])`.
- **Controlled form** with `useState` for `name`, `image`, and `price`.
- **POST then append** — the new plant comes from the API response, so the page
  and backend stay in sync.
- **Form reset** after a successful submission.
- **Case-insensitive search** using `String.prototype.includes()`.
- **Local stock state** in each `PlantCard`, with no persistence.

### Getting started

Install dependencies:

```bash
npm install
```

Start the backend on port `6001`:

```bash
npm run server
```

In a second terminal, start the app:

```bash
npm run dev
```

Verify the API at <http://localhost:6001/plants> first, then open the Vite URL.

### Automated tests

```bash
npm test
```

Result:

```text
Test Files  5 passed (5)
Tests       10 passed (10)
```

| Suite | Tests | Coverage |
| --- | --- | --- |
| `AllPlants.test.jsx` | 2 | Renders the API collection and does not hardcode plants |
| `CreatePlant.test.jsx` | 1 | POST body, backend response, and new plant rendering |
| `InStock.test.jsx` | 1 | Clicking **In Stock** reveals **Out of Stock** |
| `SearchPlants.test.jsx` | 1 | Filters by name (`aloe` → 1, `p` → 3) |
| `App.test.jsx` | 5 | Imports and runs the four deliverable suites |

### Manual and end-to-end verification

- Started `json-server` on a temporary copy of `db.json` and the Vite dev server.
- Confirmed all **7 plants** render with their names, prices, and images.
- Added a plant through the form; the new row appeared and the backend collection
  grew to **8**.
- Marked the first plant as sold out; its button changed to **Out of Stock**.
- Searched `aloe` → 1 result; cleared the search → all 7 returned; searched `p` →
  **ZZ Plant**, **Pilea peperomioides**, and **Pothos**.
- Confirmed the browser console had no errors.

### Refinements

- The search is case-insensitive and matches substrings, so `aloe` finds `Aloe`
  and `p` finds all three plants containing a `p`.
- The stock toggle is deliberately **not** sent to the backend; it is a temporary
  UI state and resets on reload.
- The form uses the plant returned by `POST /plants` rather than inventing a local
  object, which keeps IDs and server-generated fields correct.

---

## Task 4: Document and Maintain

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run server` | Start `json-server` on port `6001` |
| `npm test` | Run the Vitest suite once |
| `npm run test:watch` | Run tests in watch mode |
| `npm run build` | Create the production build in `dist/` |
| `npm run preview` | Serve the production build locally |

### Maintaining the plant data

- **Seed data:** edit `db.json`. Each plant needs a unique `id`, a `name`, an
  `image` path, and a `price`.
- **Plant images:** place files in `public/images/` and reference them as
  `./images/<file>`.
- **API base URL:** both `PlantPage` and `NewPlantForm` use
  `http://localhost:6001/plants`. If the backend port changes, update both.
- **Stock state:** intentionally temporary. If persistence is added later, send a
  `PATCH /plants/:id` request and update the matching plant in `PlantPage`.
- **Search:** keep the name filter in sync with the API shape if the field names
  change.

### Future improvements

- Persist stock status through the backend.
- Add edit and delete actions.
- Add loading, empty, and error states for the fetch.
- Move the API URL into a shared configuration module.
- Add validation and feedback to the new-plant form.

### Submission

The working code is committed to the `main` branch and pushed to GitHub. CodeGrade
runs the latest commit on `main`.

---

## Rubric alignment

| Criterion | Evidence |
| --- | --- |
| **Renders all plants on page load** | `PlantPage` calls `GET /plants` in `useEffect`; `PlantList` renders a `PlantCard` for each returned plant |
| **Page form submission** | `NewPlantForm` sends `POST /plants`, receives the created plant, and `PlantPage` appends it to the page |
| **Mark item out of stock** | `PlantCard` toggles between **In Stock** and **Out of Stock** using local state |
| **Search input** | `Search` updates `searchTerm`; `PlantPage` filters names with a case-insensitive `includes()` match |

## Author

**Asman Mustafa** — [github.com/asmanmustafa](https://github.com/asmanmustafa)

Built for the Moringa School Plantshop lab.
