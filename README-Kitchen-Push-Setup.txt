VERDANT BITE — KITCHEN PUSH FILES (MATCHED TO YOUR CURRENT SUPABASE SETUP)

Upload these files into the SAME GitHub Pages folder as the Kitchen Dashboard:
- kitchen.html
- kitchen-sw.js
- kitchen-manifest.json
- kitchen-icon-192.png
- kitchen-icon-512.png
- verdant-push-config.js

KEEP your existing verdant-config.js unchanged. Do not upload or replace it.

This package is aligned with the Supabase table already created in your project:
public.kitchen_push_subscriptions (endpoint, subscription JSONB).
It also calls the already deployed Edge Function named send-kitchen-push.
The database trigger is already created in Supabase. No additional SQL is included here.

After uploading, open the Kitchen Dashboard in Chrome on Android, sign in,
and tap “Enable phone notifications” once. Allow notifications.
Then test by placing a new customer order while the phone is locked.

Limitations: Push delivery depends on Android/Chrome notification permission,
internet, battery/background restrictions, and browser support.
The public VAPID key is included in verdant-push-config.js. Never publish
the VAPID private key, PUSH_WEBHOOK_SECRET, or Supabase service-role key.
