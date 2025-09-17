Raja Luck — Complete Demo (index.php + admin.php)
Files:
- index.php      (frontend, dynamic - reads channels.json)
- admin.php      (admin panel with login, add/edit/delete, bulk add)
- channels.json  (stores channels)
- apply.php      (logs apply requests to applies.log)
- applies.log    (created after first apply)
How to install:
1. Upload all files to a PHP-capable host (public_html or similar).
2. Ensure channels.json is writable by the server (chmod 664 or 666).
3. Open admin.php in browser and login with default password: admin123 (change immediately).
4. Add channels. They will appear on index.php automatically.
5. index.php requires users to click JOIN for each channel (which opens a new tab) and enter UPI to enable APPLY.
Security notes:
- This is a demo. Protect admin.php (change default password) and restrict access on production.
- For production use a proper DB and auth system.
