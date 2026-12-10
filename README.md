# Plantsy — Plantshop Lab

A React + Vite implementation of the **Week 3 Day 12 compulsory lab: Plantshop**.

Plantsy is the admin side of a plant store. The UI is already styled; this
project adds the stateful behaviour and talks to a `json-server` backend.

## Features

1. **View all plants** — `GET /plants` on mount and render a `PlantCard` for
   each plant.
2. **Add a plant** — a controlled form sends `POST /plants` and appends the
   new plant returned by the API.
3. **Mark a plant sold out** — toggles a card between **In Stock** and
   **Out of Stock**.
4. **Search plants** — a controlled search input filters plants by name
   (case-insensitive substring match).

## API

Base URL: `http://localhost:6001`

| Method | Endpoint | Purpose             |
| ------ | -------- | ------------------- |
| GET    | `/plants`| Load all plants     |
| POST   | `/plants`| Create a new plant  |

A `POST /plants` request body looks like:

```json
{
  "name": "Aloe",
  "image": "./images/aloe.jpg",
  "price": 15.99
}
```

## Getting started

```bash
npm install
```

Start the backend (port `6001`):

```bash
npm run server
```

In a second terminal, start the app:

```bash
npm run dev
```

Verify the API at <http://localhost:6001/plants> first, then open the Vite URL.

## Tests

```bash
npm test
```

The tests mock the API and cover all four core deliverables.

## Component tree

```text
App
├── Header
└── PlantPage
    ├── NewPlantForm
    ├── Search
    └── PlantList
        └── PlantCard (one per plant)
```
