# AI-Based Intelligent Traffic Management System

## Run
Double-click `index.html` (Chrome or Edge). Internet is needed for the AI model.

1. First run: create the Admin account.
2. Settings > Load sample data (optional, for demo).
3. Employees > Add employee and assign roads.
4. Log out, then log in from the Employee tab.
5. AI Monitoring > upload a traffic video > Save result.

## Publish on GitHub Pages
1. Create a new public repository on github.com.
2. Add file > Upload files > upload `index.html` and `README.md` > Commit.
3. Settings > Pages > Source: "Deploy from a branch" > `main`, `/ (root)` > Save.
4. After a few minutes the site is at `https://<username>.github.io/<repository>/`.

## Limitations
- Static website: data is saved in each visitor's own browser (IndexedDB). It is not shared between devices.
- Login and permissions are enforced in the browser only. This is suitable for a demo or academic project, not real deployment.
- Real deployment needs a server and shared database (for example Supabase or Firebase).
- Detection uses the pretrained COCO-SSD model. Accuracy depends on video quality and angle.
- Waiting time and vehicle counts are estimates.
- Signal timings are recommendations; no physical signals are controlled.
