# Task: Notifications System

## Steps
- [x] Plan completion
- [x] 1. Database migration — add notifications table
- [x] 2. Email service — `server/services/mailService.js`
- [x] 3. Notification service — `server/services/notificationService.js`
- [x] 4. Config — add mail config to `server/config/index.js`
- [x] 5. Notification routes — `server/routes/notifications.js`
- [x] 6. Wire notifications into orders.js (create + cancel)
- [x] 7. Wire notifications into webhooks.js (payment success)
- [x] 8. Wire notifications into admin.js (status update, broadcast, deliver, cancel)
- [x] 9. Register routes in server/index.js
- [x] 10. Frontend NotificationContext — `src/context/NotificationContext.jsx`
- [x] 11. NotificationBell component with NavBar integration
- [x] 12. Notifications page — `src/pages/Notifications/Notifications.jsx`
- [x] 13. Wire NotificationProvider in main.jsx and routes in App.jsx
- [x] 14. Admin endpoint for promotion broadcast (`/api/admin/notifications/broadcast`)
- [x] 15. Build verification
- [x] 16. Added `notifyPaymentUpdate` helper (pending/success/failed)
- [x] 17. Wired payment pending notification on order creation
- [x] 18. Wired payment success + failed notifications in webhook
- [x] 19. Wired prescription approved/rejected notifications
- [x] 20. Notifications page shows ALL types (payments, orders, delivery, cancellations, returns, prescriptions, promotions, system, general)
- [x] 21. NotificationBell + page icons/styles for all notification types

optimize functionality and seo support 
