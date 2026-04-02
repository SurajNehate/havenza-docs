# US-019: Theme Toggle (Light/Dark Mode)

As a visitor or logged-in user, I want to toggle between light and dark themes on the Havenza storefront, so that I can use the application in my preferred visual mode for comfortable browsing.

## Business Case
Theme toggling is a modern UX expectation that improves accessibility and user satisfaction. Dark mode reduces eye strain in low-light environments and can save battery on OLED screens. For Havenza, supporting both themes demonstrates a polished, premium product that caters to user preferences.

## Business Logic
The theme toggle is implemented purely on the frontend using CSS custom properties (CSS variables). The selected theme is persisted in `localStorage` so it survives browser sessions. There is no backend API involved.

### Implementation
- The `AppComponent` (root component) manages a `darkMode` boolean signal.
- Theme classes (`.light-theme` / `.dark-theme`) are toggled on the `<body>` element.
- CSS variables defined for each theme control colors across all components: `--bg-primary`, `--bg-card`, `--text-primary`, `--text-secondary`, `--shadow-sm`, `--shadow-md`, etc.
- Angular Material's theming system adheres to the same theme variables.

### Storage
- Key: `theme` in `localStorage`
- Values: `'light'` or `'dark'`
- Default: `'light'` (if no preference set)

### Frontend Integration
- Toggle button is in the `ClientLayoutComponent` navigation bar (sun/moon icon).
- Toggle is visible on all client-facing pages.
- Admin portal may have its own separate theme or inherit.

## Step-by-Step Flow

### Positive Scenario
1. User opens the Havenza homepage in light mode (default).
2. User clicks the theme toggle icon (moon icon 🌙) in the navigation bar.
3. The entire application transitions to dark mode with smooth color changes.
4. Toggle icon changes to sun icon ☀️.
5. `localStorage.setItem('theme', 'dark')` persists the preference.
6. User navigates to other pages → dark mode persists.
7. User closes browser, reopens → dark mode is restored from `localStorage`.
8. User clicks toggle again → switches back to light mode.

## Positive Scenarios
1. **Default Light**: Fresh visit loads in light mode.
2. **Toggle to Dark**: Clicking moon icon → entire UI switches to dark theme.
3. **Toggle to Light**: Clicking sun icon → UI switches back to light theme.
4. **Persistence**: Theme choice survives page refresh and browser restart.
5. **All Pages**: Theme applies to homepage, product pages, cart, orders, profile, etc.
6. **Smooth Transition**: CSS transitions provide smooth color changes.

## Negative Scenarios and Error Messages
1. **localStorage Unavailable**: In incognito/restricted mode → theme defaults to light, no persistence.
2. **SSR Context**: Server-side rendering cannot access `localStorage` → `isPlatformBrowser` check prevents errors.

## Acceptance Criteria
- [ ] Theme toggle button is visible in the navigation bar.
- [ ] Default theme is light mode.
- [ ] Clicking toggle switches between light and dark themes.
- [ ] Toggle icon changes between sun and moon.
- [ ] Theme is persisted in `localStorage` under key `theme`.
- [ ] Theme survives page refresh.
- [ ] Theme applies consistently across all pages and components.
- [ ] CSS transitions provide smooth theme changes.
- [ ] No errors in SSR context (server-side rendering).
