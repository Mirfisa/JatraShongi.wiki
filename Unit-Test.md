# Unit Testing Documentation

This document provides a comprehensive overview of the unit tests covering the core business logic and critical React components of the application. The documentation outlines the coverage areas and the specific, expected results for key assertions.

### Frameworks
- **Test Runner:** Vitest (https://vitest.dev/)
- **Component Testing:** @testing-library/react (https://testing-library.com/docs/react-testing-library/intro/)

---

# I. Utility Function Tests (.ts files)

These tests focus on verifying business logic and utility functions, ensuring accuracy in calculations and data manipulation, independent of the UI.

---

## 1. `fareCalculator.test.ts`

**Purpose:** Tests core utility functions related to route calculation—fare, distance, travel time, and route selection.

| Test Scenario / Function Tested | Key Test Coverage Areas | Key Result / Assertion |
|--------------------------------|---------------------------|-------------------------|
| `calculateFare(10)` | Calculates fare with default rate (2.45/km). | `toBe(24.5)` |
| `calculateFare(2, 2.45, 10)` | Applies minimum fare when calculated value is lower. | `toBe(10)` |
| `calculateFare(5, 3.0, 10)` | Handles custom rate per km. | `toBe(15)` |
| `calculateDistanceFromStops` | Calculates total distance (8 stops × 1.2 km). | `toBe(9.6)` |
| `calculateTravelTime` | Calculates travel time (8 stops × 5 mins). | `toBe(40)` |
| `findShortestRoute` | Finds route with minimum distance (id: 2). | `id toBe(2)` |
| `findFastestRoute` | Finds route with minimum duration (id: 2). | `id toBe(2)` |

---

## 2. `shortestTime.test.ts`

**Purpose:** Verifies travel time calculations and identifies the fastest route.

| Test Scenario / Function Tested | Key Test Coverage Areas | Key Result / Assertion |
|--------------------------------|---------------------------|-------------------------|
| `calculateTravelTime(10)` | Default 5 mins per stop. | `toBe(50)` |
| `calculateTravelTime(8, 3)` | Custom minutes per stop. | `toBe(24)` |
| `calculateTravelTime(0)` | Zero-stop edge case. | `toBe(0)` |
| `formatTravelTime(75)` | Format raw minutes. | `toBe('1h 15m')` |
| `findFastestRoute (Route 2)` | Fastest route: 18 stops × 5 mins. | `durationMinutes toBe(90)` and `name toBe('Express Route')` |

---

# II. Service Logic Tests (.ts files)

Tests authentication service logic with mocked API interactions.

---

## 3. `authService.login.test.ts`

**Purpose:** Tests `authService.login` and validates authentication flows/error handling.

| Test Scenario / Function Tested | Key Test Coverage Areas | Key Result / Assertion |
|--------------------------------|---------------------------|-------------------------|
| Successful Login | Returns mock user on HTTP 200. | `toEqual(mockUser)` |
| Invalid Credentials | Empty API array triggers error. | `rejects.toThrow('Invalid credentials')` |
| Network/API Error | Non-OK response triggers error. | `rejects.toThrow('Authentication failed')` |
| Multiple User Matches | Returns only the first user. | `id toBe('1')` |

---

# III. React Component Tests (.tsx files)

These tests ensure UI renders correctly, responds to user actions, and updates state visually.

---

## 4. `BusRating.test.tsx`

**Component:** `BusRating` – star rating UI element.

| Test Scenario / Function Tested | Key Test Coverage Areas | Key Result / Assertion |
|--------------------------------|---------------------------|-------------------------|
| Rendering Structure | Renders exactly 5 star buttons. | `toHaveLength(5)` |
| Value Display | 3 filled + 2 empty stars for `value={3}`. | Stars 0–2 → `text-yellow-400` |
| Value 5 Display | All 5 stars filled. | All stars → `text-yellow-400` |
| Interactivity (Click) | `onChange` receives correct rating on click. | `toHaveBeenCalledWith(2)` |
| Read-Only Mode | No hover/interaction styling changes. | Classes unchanged |

---

## 5. `RouteSearch.test.tsx`

**Component:** `RouteSearch` – handles origin/destination input, searching, and displaying results.

| Test Scenario / Function Tested | Key Test Coverage Areas | Key Result / Assertion |
|--------------------------------|---------------------------|-------------------------|
| Initial Render | Input fields + button shown. | At least 2 textboxes exist |
| Search Button | Search button visible. | `getByRole('button', { name: /search/i })` |
| Time and Distance Display | Results appear after simulated search. | Result elements in DOM |
| Route Selection | Calls callback on selecting a route. | `mockOnSelectRoute` called |
| Routing Setup | Renders correctly within `BrowserRouter`. | No routing errors |

---
