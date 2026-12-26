AI CREATOR STUDIO V5 — GEMINI AI + PWA

WHAT IS INCLUDED
- Mobile-friendly AI Creator Studio with 3 channel profiles
- Real Gemini generation for Script, SEO, Thumbnail prompts, Music and Video plans
- Secure Netlify Function: the Gemini API key stays on the server, not in index.html
- PWA install support and local project library

IMPORTANT: This is a Netlify deployment package, not a standalone offline HTML app or APK. Real Gemini AI requires deployment with Netlify Functions.

DEPLOY ON NETLIFY (PHONE-FRIENDLY)
1. Open https://app.netlify.com/ and sign in.
2. Open your existing AI Creator Studio site.
3. Go to Project configuration > Environment variables.
4. Add variable name: GEMINI_API_KEY
5. Paste your Google AI Studio key as the value. Save. Do not put the key in index.html or share it.
6. IMPORTANT: To run the Gemini server function, deploy this project through a Git-connected Netlify build (recommended: upload these files into a GitHub repository, then connect that repository to Netlify) or use Netlify CLI. A plain HTML-only upload/preview will not run the server function. Keep netlify/ folder and netlify.toml at the project root.
7. Trigger a fresh deploy after adding the environment variable.
8. Open your website in Chrome, refresh, then tap Test Gemini Connection.

OPTIONAL MODEL SETTING
If your Google AI Studio account does not have access to the default model, add another Netlify environment variable named GEMINI_MODEL with a currently available text model shown in Google AI Studio, then redeploy. Default: gemini-3.8-flash.

SECURITY
- Never paste the API key into the HTML or JavaScript files.
- The server function keeps the key private, but the public website endpoint can still be called by visitors. Do not publish/share the site widely until you add access control or rate limiting, and monitor API usage/quotas in Google AI Studio.
- Free-tier availability, model access and quotas depend on Google's current terms and account eligibility.

TROUBLESHOOTING
- “GEMINI_API_KEY is not set”: add the variable in Netlify and redeploy.
- 404/model not found: set GEMINI_MODEL to a currently available model in your AI Studio account and redeploy.
- 400/403: check key validity, API access, project restrictions and quota.
- If old app screen remains, refresh the site or clear its cached site data in Chrome.
