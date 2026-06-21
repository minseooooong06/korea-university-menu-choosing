# Korea University Restaurant Recommendation Website

We will build a premium, highly interactive web application for Korea University students to find and choose restaurants around the Anam campus. The project will feature a Python (Flask) backend and a highly polished, responsive front-end designed with KU's official colors (crimson red and gold), sleek animations, and a rich restaurant database.

## Design Concept & Aesthetics
1. **Brand Colors**: 
   - Primary: Crimson Burgundy (`#862633` / HSL `352°, 56%, 34%`) - representing Korea University.
   - Secondary: Metallic Gold (`#8A7246` / HSL `39°, 33%, 41%`) - representing premium quality and tradition.
   - Backgrounds: Sleek Dark Mode option alongside a clean Crimson-tinted Light Mode using glassmorphism.
2. **Typography**: Google Fonts - 'Outfit' and 'Noto Sans KR' for a modern, tech-forward, yet readable feel.
3. **Animations**: 
   - Micro-interactions on category chips (hover bounce, active glow).
   - Smooth fade-in transitions for restaurant lists.
   - A dynamic "What should I eat today?" (오늘 뭐 먹지?) random selector with a slot-machine roll animation.
4. **Layout**: Responsive grid that adapts beautifully from desktop to mobile screens (highly optimized for smartphone use, as students often use it on the go).

---

## Proposed Directory Structure

We will place all files inside the workspace directory: `C:\Users\ymcom\.gemini\antigravity\scratch\ku-restaurant-recommendation/`

```
ku-restaurant-recommendation/
│
├── app.py                      # Flask Application Entry Point (routing & API)
├── data.py                     # Rich restaurant dataset (Anam-dong area)
├── requirements.txt            # Python dependencies (Flask, etc.)
│
├── templates/
│   └── index.html              # Main single-page web app template
│
└── static/
    ├── css/
    │   └── style.css           # Premium stylesheet (KU crimson theme, responsive grid)
    ├── js/
    │   └── main.js             # Frontend logic, state management, and animations
    └── images/
        ├── hero_bg.jpg         # Hero banner image (to be generated)
        ├── food_korean.jpg     # Korean food category image (to be generated)
        ├── food_western.jpg    # Western food category image (to be generated)
        └── food_japanese.jpg   # Japanese food category image (to be generated)
```

---

## Proposed Changes

### Backend Component (Python / Flask)

#### [NEW] [app.py](file:///C:/Users/ymcom/.gemini/antigravity/scratch/ku-restaurant-recommendation/app.py)
A lightweight Flask server that serves the UI templates and provides API endpoints:
- `/api/restaurants`: Returns the list of restaurants, support filtering by category, search query, or menu.
- `/api/categories`: Returns categories and associated menus.
- `/api/random`: Returns a random restaurant based on optional category filter.

#### [NEW] [data.py](file:///C:/Users/ymcom/.gemini/antigravity/scratch/ku-restaurant-recommendation/data.py)
A structured dataset containing 15+ highly recognizable Anam-dong/Korea University restaurants. Each restaurant entry will have:
- `id`: Unique identifier.
- `name`: Restaurant name (e.g., 고른햇살, 야마토텐동, 용초수, 무르무르드구스토, 어흥식당).
- `category`: 한식(Korean), 중식(Chinese), 일식(Japanese), 양식(Western), 분식(Snack).
- `menus`: List of specific menus (e.g., ["야채김밥", "참치김밥", "라볶이"] for 고른햇살).
- `price_range`: ₩, ₩₩, ₩₩₩.
- `rating`: Star rating out of 5 (e.g., 4.7).
- `location`: Specific campus zone (e.g., 참살이길, 안암역, 정대후문, 제기동).
- `coords`: Simulated local coordinates for relative campus map representation.
- `hours`: Operating hours (e.g., "09:00 - 23:30").
- `description`: A student-friendly hook/review.
- `image`: URL or local static image path.

#### [NEW] [requirements.txt](file:///C:/Users/ymcom/.gemini/antigravity/scratch/ku-restaurant-recommendation/requirements.txt)
Dependencies listing:
- `flask`

---

### Frontend Component (HTML/CSS/JS)

#### [NEW] [index.html](file:///C:/Users/ymcom/.gemini/antigravity/scratch/ku-restaurant-recommendation/templates/index.html)
A modern Single Page Application interface containing:
- **Hero Section**: Sleek header with the Crimson branding, slogan ("고대생을 위한 맛집 나침반"), a global search bar, and a "오늘 뭐 먹지?" (Random Spin) call to action.
- **Category & Menu Filters**: 
  - Visual category chips (with icons) that slide or wrap.
  - Sub-category menu pills that appear dynamically based on the selected category.
- **Main List Area**: A grid of beautifully animated cards showing restaurant quick info (rating, category, core menus, location, status).
- **Interactive Details Modal**: Renders when a restaurant card is clicked, showcasing:
  - Photo banner.
  - Signature menu items with pricing.
  - Simulated campus map (showing relative distance to KU landmark buildings like the Central Library or Aegneung Square).
  - Operating hours and contact.
- **"오늘 뭐 먹지?" Interactive Slot Modal**: A fun slot-machine component that spins through food items and selects one randomly.

#### [NEW] [style.css](file:///C:/Users/ymcom/.gemini/antigravity/scratch/ku-restaurant-recommendation/static/css/style.css)
- Custom CSS properties defining a rich Crimson-Gold palette.
- Modern CSS grid/flexbox structures.
- Glassmorphic navigation and card design (`backdrop-filter`).
- Micro-animations for button hovers, page transitions, and the slot machine effect.
- Fully responsive media queries (mobile-first approach).

#### [NEW] [main.js](file:///C:/Users/ymcom/.gemini/antigravity/scratch/ku-restaurant-recommendation/static/js/main.js)
- Direct API fetch and client-side filtering state.
- Dynamic DOM updating for category-menu mapping.
- Modal open/close handlers with slide-up animations.
- Custom canvas or SVG-based relative campus map drawing.
- Logic for the randomized "오늘 뭐 먹지?" selector.

---

## Verification Plan

### Automated Verification
We will run and verify the web application:
1. Run `python -m flask run` or equivalent to start the development server.
2. Verify Flask starts without syntax or import errors.

### Manual Verification
1. Open the local address (e.g., `http://127.0.0.1:5000`) in a web browser.
2. Verify the responsive layout:
   - Resize browser to mobile width and verify that grid collapses cleanly and the layout remains usable.
3. Test interaction flow:
   - Click **양식 (Western)** -> verify menus like **파스타, 피자, 스테이크** appear.
   - Click **파스타** -> verify only restaurants serving pasta are displayed (e.g., 무르무르드구스토).
   - Click a restaurant card -> verify details modal opens with menu prices, hours, and relative map location.
4. Test search functionality:
   - Type "김밥" in the search box -> verify "고른햇살" appears.
5. Test the **"오늘 뭐 먹지?"** random picker:
   - Click the button -> verify slot-machine spinner animates and highlights a recommended restaurant.
