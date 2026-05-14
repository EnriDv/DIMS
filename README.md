# DIMS Project (Astro + .NET Core)

## CI/CD Pipeline Guarantees

This project uses a robust GitHub Actions workflow (`.github/workflows/ci-cd.yml`) designed following best practices and containerized patterns. The pipeline guarantees the following:

1. **Code Quality & Correctness (Validation Logic):** 
   Every push or pull request to `main` or `develop` triggers validation jobs (`validate-frontend` and `validate-backend`). These jobs ensure that frontend code passes Biome linting/formatting (`npm run validate`) and that the .NET backend compiles successfully without errors (`dotnet build`), preventing broken code from progressing.

2. **Immutable Build Artifacts:** 
   Upon successful validation of the `main` or `develop` branches, the pipeline builds the Docker images for both the Frontend and Backend, tagging them with the unique Git commit SHA (`github.sha`). This ensures the exact code validated is what gets packaged and deployed.

3. **Separation of Concerns:** 
   Validation jobs are distinctly separated from the build and deployment jobs. Deployment only occurs if both validation and building pass sequentially, avoiding wasted resources or partial releases.

4. **Secure, Environment-Gated Deployments:** 
   The deployment job (`deploy-production`) is restricted to the `main` branch and utilizes GitHub **Environments**. This enforces environment-specific protection rules (like required manual approvals) and safely injects scoped credentials (e.g., `secrets.PROD_SSH_KEY`) only when necessary, preventing credential leaks during standard pull requests.
