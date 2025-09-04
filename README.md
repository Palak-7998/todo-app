# Smart To-Do (Full)

This is the full-featured Smart To-Do single-file web app.

Features:
- Add tasks with title, priority, and optional due date
- Inline edit task title
- Mark tasks complete / active
- Filters: All, Active, Completed, High priority, Due today
- Search tasks
- Export/Import tasks as JSON
- Clear completed tasks
- Saves data to browser localStorage (offline-friendly)

## How to deploy

### GitHub Pages
1. Create a new repository on GitHub (public).
2. Upload `index.html` to the repository root and commit.
3. In **Settings → Pages**, select branch `main` and folder `/ (root)` and save.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>`

### Netlify Drop
1. Go to https://app.netlify.com/drop
2. Drag & drop the ZIP file (or the single `index.html`).
3. Netlify will publish a URL instantly.