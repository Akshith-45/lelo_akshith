# LeLo – Item Management & Cloudinary Integration

- **Project:** LeLo (*Need It? LeLo. Have It? DeDo!*)
- **Member Name:** Akshith
- **GitHub Username:** [`Akshith-45`](https://github.com/Akshith-45)
- **Assigned Module:** Item Management & Cloudinary Integration
- **Main Integrated Repository:** [roopasanthoshi/Lelo](https://github.com/roopasanthoshi/Lelo)

## Module Purpose
This module enables students to list items for lending, manage and edit their listings (including lending deadlines), delete unused listings safely, and upload or replace item images using Cloudinary.

## Main Functionalities
- Add Item form with name, category, description, availability status, required lending deadline (**"I need this item back by"**), and optional image file upload or external `http://`/`https://` image URL.
- Validation ensuring lending deadlines are valid and not in the past.
- My Items page with edit modal (name, category, description, status, lending deadline, image replacement) and delete confirmation modal.
- Automatic deadline-based availability status (`Available`, `Unavailable`, `Deadline Passed`).
- Guards preventing deletion or changing status to `Available` while an item has an active borrowing (`Accepted`, `Return Pending Confirmation`, or `Return Disputed`).
- Signed server-side image uploads to Cloudinary via Multer `memoryStorage` and automatic cleanup of replaced/deleted Cloudinary images.
- Privacy enforcement: item endpoints never return owner phone numbers.

## Module Files
### Frontend Files
- `frontend/src/pages/AddItemPage.jsx` – New item listing form with lending deadline and upload/URL tabs
- `frontend/src/pages/MyItemsPage.jsx` – Owner's listings with edit modal (including deadline & image replacement) and delete confirmation
- `frontend/src/components/ItemCard.jsx` *(shared with Dhivija)* – Reusable item card showing deadline and effective status
- `frontend/src/pages/ItemDetailsPage.jsx` *(shared with Indhu)* – Item details display with owner info (no phone number) and deadline banner

### Backend Files
- `backend/controllers/itemController.js` *(search/filter shared with Dhivija)* – Item CRUD, deadline validation, computed availability, and Cloudinary upload/cleanup
- `backend/routes/itemRoutes.js` – Public & protected item routes (`GET /`, `GET /my`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id`)
- `backend/models/Item.js` – Mongoose Item schema with `lendingDeadline` and indexes
- `backend/config/cloudinary.js` – Cloudinary config, signed buffer upload, public ID extractor, and delete helper
- `backend/middleware/uploadMiddleware.js` – Multer image upload validation middleware

## Shared Dependencies (Used Across Multiple LeLo Modules)
These files are included as reference dependencies only and are **not** exclusively owned by this module:
- `frontend/src/utils/dateUtils.js` *(shared date formatting & deadline helpers)*
- `frontend/src/api.js` *(shared API helper and `getImageUrl`)*
- `frontend/src/App.jsx` *(shared route registry)*
- `frontend/src/context/AuthContext.jsx` *(shared auth state)*
- `frontend/src/styles/global.css` *(shared light & dark theme CSS)*
- `backend/middleware/authMiddleware.js` *(shared JWT verification middleware)*
- `backend/utils/dateUtils.js` *(shared server-side date-only comparison helpers)*

## Technologies & Important Concepts
- **Express.js RESTful CRUD APIs** with ownership authorization checks
- **Multer (`memoryStorage`)** for validated multipart file uploads
- **Cloudinary** for cloud image hosting, signed uploads, and asset cleanup
- **FormData** for sending text fields + image files from React
- **Mongoose** schema design, indexing, and computed availability

## Relationship with the Complete LeLo Application
This repository holds **only** Akshith's module files and necessary shared references for documentation and module work. The complete runnable LeLo application (all four modules integrated together, `package.json`, `server.js`, and build configuration) lives in [`roopasanthoshi/Lelo`](https://github.com/roopasanthoshi/Lelo). Updates are contributed to the main repository through feature branches and Pull Requests.
