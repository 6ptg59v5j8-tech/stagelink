# StageLink website

Responsive StageLink product website with a password-protected screenshot manager.

## Cloudflare Pages configuration
- Framework preset: None
- Build command: leave blank
- Build output directory: / (or . if required by the dashboard)
- Add a Cloudflare R2 bucket binding named MEDIA and connect it to a bucket (for example, stagelink-site-media).
- Add a Pages environment variable/secret named ADMIN_PASSWORD. Set it to the initial password you chose, then change it to a unique password before sharing the admin URL.
- Deploy the latest commit.

## Screenshot admin
Open /admin/ and sign in with the ADMIN_PASSWORD secret. Upload JPG, PNG or WebP screenshots (maximum 8 MB), add a caption, and remove images. Screenshots are stored in the MEDIA R2 bucket and displayed in the Product screenshots section.

The password is checked server-side and never shipped to browser JavaScript. The session cookie is HttpOnly, Secure, SameSite=Strict and expires after eight hours. StageLink is described as in development.

Latest website update: the live product area and screenshot gallery load images from the Cloudflare R2 `MEDIA` binding.
