# AI Dancing website

The repository contains the static English website for AI Dancing on Android. It serves HTML, CSS and local assets directly from the repository root.

## Hosting

- **Cloudflare Pages** — Connect the repository under Workers & Pages. Select framework preset **None**, leave the build command blank, and enter `/` as the output directory. Add the domain under **Custom domains**.
- **Vercel** — Import the repository as a project. Select framework preset **Other**, leave the build command blank, and use `.` as the output directory. Add the domain under **Settings → Domains**.

On the selected domain, verify that a missing nested URL uses the custom 404 page and that the following paths are publicly accessible.

| Path | Where it is used |
| --- | --- |
| `/policies.html` | Google Play Privacy Policy URL |
| `/policies.html#delete-data` | Google Play Data safety deletion URL |
| `/terms.html` | AI Dancing Terms of Use |
| `/app-ads.txt` | Root of the developer website domain listed on Google Play |

The download links use the supplied Android package ID. Verify the listing is publicly reachable when preparing the store release. The current `app-ads.txt` contains the supplied comment and can be updated when seller lines are available.
