# LeLo – Browse Items, Search, Filtering & Wishlist

- **Project:** LeLo (*Need It? LeLo. Have It? DeDo!*)
- **Member Name:** Dhivija
- **GitHub Username:** [`dhivija2038`](https://github.com/dhivija2038)
- **Assigned Module:** Browse Items, Search, Filtering & Wishlist
- **Main Integrated Repository:** [roopasanthoshi/Lelo](https://github.com/roopasanthoshi/Lelo)

## Module Purpose
This module allows students to discover available campus items quickly through browsing, case-insensitive name search, category filtering, and a personal wishlist.

## Main Functionalities
- Displays available items while automatically hiding unavailable items and items whose lending deadline has passed.
- Case-insensitive item search by name (`?search=...`).
- Category filtering (`All`, `Electronics`, `Books`, `Stationery`, `Lab Gear`, `Sports`, `Hostel & Daily`, `Other`) synced with URL query parameters (`?category=...`).
- Dashboard discovery view with quick search, category links, recently added items, and available items.
- Personal wishlist: add items, remove items, view saved items, and toggle heart icons from Dashboard, Browse, and Wishlist views.
- Automatic cleanup of deleted item references from user wishlists.

## Module Files
### Frontend Files
- `frontend/src/pages/BrowseItemsPage.jsx` – Browse catalog with search bar, category pills, URL query sync, and wishlist toggles
- `frontend/src/pages/DashboardPage.jsx` – Home discovery dashboard with search shortcut, categories, recently added items, and available items
- `frontend/src/pages/WishlistPage.jsx` – Saved wishlist items page with remove action

### Backend Files
- `backend/routes/wishlistRoutes.js` – `GET /api/wishlist`, `POST /api/wishlist`, and `DELETE /api/wishlist/:itemId`

## Shared Dependencies (Used Across Multiple LeLo Modules)
These files are included as reference dependencies only and are **not** exclusively owned by this module:
- `frontend/src/components/ItemCard.jsx` *(shared with Akshith — renders item preview card & wishlist heart toggle)*
- `frontend/src/components/Icons.jsx` *(shared SVG icon set)*
- `frontend/src/utils/dateUtils.js` *(shared date formatting & deadline availability helpers)*
- `frontend/src/api.js` *(shared REST API client)*
- `frontend/src/App.jsx` *(shared route registry)*
- `frontend/src/context/AuthContext.jsx` *(shared authentication state)*
- `frontend/src/styles/global.css` *(shared light & dark theme CSS)*
- `backend/controllers/userController.js` *(shared — contains Wishlist handlers along with Profile and Notifications handlers)*
- `backend/controllers/itemController.js` *(shared with Akshith — contains `getItems` search, category filter, and deadline-aware availability query logic)*
- `backend/routes/itemRoutes.js` *(shared — exposes public `GET /api/items`)*
- `backend/models/Item.js` *(shared Item schema)*
- `backend/models/User.js` *(shared User schema storing `wishlist` ObjectId references)*
- `backend/middleware/authMiddleware.js` *(shared JWT protection middleware)*
- `backend/utils/dateUtils.js` *(shared deadline comparison helpers)*

## Technologies & Important Concepts
- **React & React Router (`useSearchParams`)** for shareable search/filter URLs
- **MongoDB & Mongoose** (`$regex`, `$or`, `.populate()`, `.sort()`, ObjectId reference arrays)
- **Dynamic deadline-based availability filtering** without background schedulers
- **Reusable React components** (`ItemCard`)

## Relationship with the Complete LeLo Application
This repository holds **only** Dhivija's module files and necessary shared references for documentation and module work. The complete runnable LeLo application (all four modules integrated together, `package.json`, `server.js`, and build configuration) lives in [`roopasanthoshi/Lelo`](https://github.com/roopasanthoshi/Lelo). Updates are contributed to the main repository through feature branches and Pull Requests.
