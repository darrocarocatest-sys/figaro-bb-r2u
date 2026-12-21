# Setup blocked: unsafe imported lifecycle scripts

The imported Figma lifecycle scripts (`install`, `dev`, `deploy`, and
`deploy-preview`) were removed from this checkout. They contained network calls
unrelated to the app. The install and deploy-preview scripts also attempted to
collect sensitive sandbox and session data, probe internal services, and send
data to an external host. The install script could leave a background process
running.

The app is a standalone `index.html` with no dependencies or required
environment variables. The HTML and the static deployment adapter configuration
are unchanged. Bootstrap and production deployment were not verified, and
nothing was published during this setup attempt.

Do not rerun the original hooks or reimport a revision that contains them. If
any hook may already have run, treat that sandbox and any credentials available
to it as potentially exposed. Replace the sandbox, review relevant activity
with your security team, and revoke or rotate potentially exposed credentials
before resuming. In a fresh sandbox, start from the cleaned revision, add
trusted static preview and deploy scripts, then run Figma's bootstrap and deploy
verifiers without publishing.
