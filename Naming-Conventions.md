<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Naming Conventions</h1>
<p>Stack: React + TypeScript (frontend), Node.js (backend), MySQL (database), Google OAuth (auth), Docker + GHCR (hosting), GitHub Actions (CI/CD).</p>
<h2>Files &amp; Folders</h2>

Type | Convention | Example
-- | -- | --
React component file | PascalCase | UserProfile.tsx
Non-component TS file (hooks, utils, services) | camelCase | useAuth.ts, formatDate.ts
Folders | kebab-case | user-profile/, api-clients/
Test file | same name + .test.ts(x) | UserProfile.test.tsx
CSS file | matches component, kebab-case if standalone | UserProfile.css, reset-styles.css

</body></html><!--EndFragment-->
</body>
</html>