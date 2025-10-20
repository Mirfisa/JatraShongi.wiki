# Coding Conventions and Guidelines


## 1. General Principles
- Write clean, consistent, and readable code.  
- Follow **DRY (Don’t Repeat Yourself)** and **KISS (Keep It Simple, Stupid)**.  
- Every new file, function, or component should be **self-documented and typed**.  
- Use **ESLint** and **Prettier** to automatically format and lint code before commits.  

---

## 2. Naming Conventions

**Variables & Functions:**  
Use `camelCase` for variables, constants (non-global), and functions.  
Example:  
```ts
const busFare = 20;
const getRouteDetails = () => { ... };
```

**Components & Classes:**  
Use `PascalCase` for React components, classes, and interfaces.  
Example:  
```ts
function BusCard() { ... }
class RouteManager { ... }
interface BusStop { ... }
```

**Files & Folders:**  
Use `kebab-case` (lowercase with hyphens).  
```
/components/bus-card.tsx
/hooks/use-route.ts
/pages/home.tsx
```

**Constants:**  
Use `UPPER_SNAKE_CASE` for constants.  
Example:  
```ts
const BASE_API_URL = "https://api.busservice.com";
```

**Interfaces & Types:**  
Prefix with capital `I` for interfaces, and `T` for types.  
Example:  
```ts
interface IBus { id: number; name: string; }
type TBusStop = { name: string; latitude: number; longitude: number; };
```

---

## 3. Code Layout & Style
- Use **2 spaces** per indentation level.  
- Prefer **spaces over tabs**.  
- Keep lines **under 100 characters**.  
- Always use **semicolons** and **curly braces**.  
- Add **blank lines** between logical sections.  

---

## 4. React + TypeScript Specific Rules
- Always use **functional components** (no class components).  
- Define **props and state types** explicitly.  
- Hook names must start with **“use”**.  
- Import order: **React → third-party → internal → local styles.**  

---

## 5. Comments & Documentation
- Use comments only when necessary and keep them accurate.  
- Use **JSDoc style** for describing functions and components.  

Example:  
```ts
/**
 * Calculate shortest bus route between two stops.
 * @param from - Starting bus stop name
 * @param to - Destination bus stop name
 * @returns Shortest route object
 */
```

---

## 6. Git & Branching Guidelines
- **main** → Stable production branch  
- **dev** → Development branch  
- **feature/** → New features  
- **fix/** → Bug fixes  
- **refactor/** → Code improvements  

Example:  
```
feature/add-bus-rating
```

---

## 7. Folder Structure (Suggested)
```
src/
├── components/
│   ├── BusCard.tsx
│   ├── RouteMap.tsx
│   └── RatingModal.tsx
├── pages/
│   ├── Home.tsx
│   └── Report.tsx
├── hooks/
│   ├── useFetch.ts
│   └── useBusRoutes.ts
├── utils/
│   ├── calculateFare.ts
│   ├── shortestPath.ts
│   └── api.ts
├── types/
│   ├── bus.ts
│   └── route.ts
├── assets/
│   ├── icons/
│   ├── images/
│   └── fonts/
└── App.tsx
```

---

## 8. Localization (Bangla Support)
- Store all translatable strings in `/locales` folder.  
- Use **i18next** or a similar library.  

Example:  
```
locales/
├── en.json
└── bn.json
```

---

## 9. Error Handling
- Always handle API and user input errors gracefully.  

Example:  
```ts
try {
  const data = await fetchRoutes();
} catch (error) {
  console.error("Failed to fetch routes:", error);
}
```

---

## 10. Testing & QA
- Use **Jest** and **React Testing Library** for testing.  
- Write test files beside code files (e.g., `BusCard.test.tsx`).  
- Each component should have **at least one rendering test**.  

---

## 11. Final Notes
- Keep the app **accessible (a11y)** and **responsive**.  
- Use **TypeScript everywhere**, avoid `any`.  
- Follow consistent formatting (**Prettier + ESLint**).  
- Prioritize **performance and readability**.  
