USAA CANDIDATE PORTAL — GITHUB PAGES DEPLOYMENT

UPLOAD THESE FILES TO THE ROOT OF THE GITHUB REPOSITORY:
- index.html
- auth.html
- .nojekyll

CONFIGURED MICROSOFT 365 VALUES
Tenant ID: 3fc5d812-da80-4742-9a7c-03013dfd9059
Client ID: 4947d026-0d22-4128-8a85-1dd657679d1b
Site ID: hibrids.sharepoint.com,d72e4f59-c1d1-40fc-a37a-e03714e03e32,4d5b150d-07c1-4347-ad07-8baf5a791cec
List ID: 48a90993-d59d-4148-ac1c-fb4666f0bcf0
Source label: USAA Candidate Portal v1.1

NOTE ON APP REGISTRATION
This package intentionally keeps the same temporary Microsoft Entra app registration used by the previous portal.
Because the app registration is unchanged, make sure the new GitHub Pages auth URL is added as a Single-page application redirect URI in the same app registration before testing.

REQUIRED REDIRECT URI
Add the exact deployed auth.html URL under:
Microsoft Entra admin center > App registrations > Authentication > Single-page application.

Example:
https://hibrids-human-intelligence.github.io/<repository-name>/auth.html

ENTRA API PERMISSIONS
The app requests these delegated Microsoft Graph permissions:
- Sites.ReadWrite.All — read and save evaluations
- Sites.Manage.All — create missing list columns automatically

SHAREPOINT LIST COLUMNS
The portal stores one SharePoint item per Vacancy + Candidate + Evaluator. Create or allow the portal to create these columns:
- Title — Single line of text, standard SharePoint column, used as unique record key
- VacancyKey — Single line of text
- CandidateId — Single line of text
- CandidateName — Single line of text
- EvaluatorKey — Single line of text
- EvaluatorName — Single line of text
- EvaluationData — Multiple lines of text, plain text JSON
- LastSavedAt — Date and time
- Source — Single line of text

DATA MODEL
Scores, comments, recommendation, and final notes are stored in EvaluationData as JSON. Do not create individual score/comment columns unless the code is intentionally redesigned.

STRICT ACCESS MODE
This build does not expose the vacancy selector until Microsoft 365 sign-in succeeds and the configured SharePoint list can be read. It does not load or persist evaluations from browser localStorage. If authentication or SharePoint access fails, the password gate remains locked.

DEPLOYMENT
1. Upload index.html, auth.html, and .nojekyll to the repository root.
2. Commit and wait for GitHub Pages deployment.
3. Confirm the deployed auth.html URL is registered in Entra.
4. Test the GitHub Pages URL directly before embedding in another site.
