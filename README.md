# SmartBazar Full Project

Includes responsive storefront, supplied logo, register/login, seller product publishing, search/category filters, cart, demo Cash-on-Delivery orders, buyer order list, admin summary and order status updates.

## Render deployment
Upload the contents of this ZIP to the repository root (so `package.json`, `server.js`, and the `public/` folder are at the same level). Create a **Web Service** connected to this repository (not Static Site). Build command: `npm install`; Start command: `npm start`; Root Directory: blank.

Optional Render environment variables: `JWT_SECRET` (long random secret), `ADMIN_EMAIL`, `ADMIN_PASSWORD`. These create the first admin account at startup. Set `DATA_DIR=/var/data` and attach a Render persistent disk mounted at `/var/data` to retain data. Without persistent disk or external database, data can be lost when the service filesystem is reset.

## Important limitations
This is a deployable starter/demo, not a production-ready commerce platform. Checkout is demo Cash on Delivery only. It does not include payment gateway, delivery integration, image upload, email/OTP verification, refunds, or production-grade database/storage. Do not accept real payments until persistent database, security review, and payment provider are configured.
