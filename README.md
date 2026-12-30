# Student Performance Analytics & Prediction System
React + FastAPI + Neon PostgreSQL + scikit-learn. All 30 starting records are fictional DEMO data.

## 1. Put it on GitHub
1. Unzip the download.
2. On github.com choose **New repository**, name it, and create it.
3. Click **uploading an existing file**, drag in everything *inside* the unzipped folder, then **Commit changes**.
4. Check that `Dockerfile` and `render.yaml` are at the top level.

## 2. Create the database
1. Sign up at neon.tech and create a project.
2. Click **Connect** and copy the connection string (starts with `postgresql://`).

## 3. Deploy
1. Sign up at render.com with GitHub.
2. Choose **New > Blueprint** and select your repository.
3. Enter `DATABASE_URL` (from Neon) and `ADMIN_PASSWORD` (your own, 8 to 72 characters). `JWT_SECRET` is generated.
4. Apply, wait for **Live**, and open the `onrender.com` link.

Login: username `admin`, password = your `ADMIN_PASSWORD`. It is set on first start only.

Build and start commands are inside the Dockerfile; you type none. Free services sleep when idle, so the first visit is slow.

## Limitations
The model learns a formula-based **synthetic** dataset, so its scores show only that it recovers that formula. They say nothing about real students.

## Run all tests (do this before deploying)
1. Upload the project to GitHub, including the `.github` folder (on a Mac, press Cmd+Shift+. to show it).
2. Open the **Actions** tab, then **Test project**. It starts on upload, or press **Run workflow**.
3. A green tick means the Docker build, startup, API, PostgreSQL, restart, browser and screen-width checks passed. If it is red, open the failed step and copy the error.
4. Download **screenshots** from the run page and look at the mobile layouts yourself.

If `.github` did not upload, choose **Add file > Create new file**, type `.github/workflows/test.yml` as the name, and paste in that file's contents.

## Demo login
Username `admin`. Password: the `ADMIN_PASSWORD` you entered in Render. No password is stored in the code.

## After deploying
- Open `your-link/api/health`; it should show `{"status":"ok"}`.
- Refresh an inner page, add a student, restart the service in Render, and check the student is still there.
