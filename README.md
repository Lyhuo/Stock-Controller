# Stock Controller

Static website (single `index.html`) with Firebase Authentication and Cloud Firestore.
Hosted on GitHub Pages.

## 1. Firebase (project stock-controller-12f62)
1. Authentication > Sign-in method: Email/Password must be enabled.
2. Authentication > Settings > Authorized domains: add `YOUR-USERNAME.github.io`.
3. Firestore > Rules: paste the content of `firestore.rules` and Publish.
4. Firestore > Data > collection `number` > document `your-email@example.com` (lowercase):
   set field `role` = `admin` (and optional `name` = your name). Do this for your own email first.
   Other roles: `manager`, `staff`, `viewer`. Optional field `active` = false disables a user.
   After that, add other users from the website: Users page (admin only).

## 2. GitHub Pages
1. Create a repository, upload `index.html`, the `img` folder and `.nojekyll`.
2. Settings > Pages > Deploy from a branch > `main` / root.
3. Open `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Roles
| Role | Can do |
|---|---|
| admin | Everything, plus Activity log (undo) and Users |
| manager | Edit stock, sync Excel, approve/edit/delete records |
| staff | View and submit requests |
| viewer | View only |

The Firebase web config in `index.html` is public by design. Access is enforced by the rules in `firestore.rules`.
