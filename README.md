# AVD Associate Assessment (GitHub Pages)

60-question static exam. No backend or database required.

## Publish on GitHub Pages
1. Create a public GitHub repository named `avd-assessment` under `NitinKaju`.
2. Upload **index.html** into the repository root and commit.
3. Open repository **Settings > Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/(root)**, then Save.
5. Once deployed, visit `https://nitinkaju.github.io/avd-assessment/`. It may take a few minutes to become available.

## How it works
- Associate enters name, selects answers and clicks **Complete exam & view results**.
- The browser immediately displays the score and full question-by-question review.
- A CSV report automatically downloads with name, local completion time, percentage, selected and correct answers.
- If browser blocks the automatic download, click **Download CSV report again**.
- The associate must send the downloaded report to the evaluator. GitHub Pages does **not** store attempts or provide a central results dashboard.
- For a PDF, use **Print / save results as PDF**.
- The answer key is present in the page source because this is a static, client-side exam. This is suitable for learning checks, not secure proctored testing.
