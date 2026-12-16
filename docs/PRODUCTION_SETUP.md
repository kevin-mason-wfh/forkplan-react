# Production setup and release process

Account `975046659930`, region `eu-west-2`, repo `kevin-mason-wfh/forkplan-react`.

## Pipeline at a glance

| | Dev | Production |
|---|---|---|
| Workflow | `.github/workflows/deploy-dev.yml` | `.github/workflows/release.yml` |
| Trigger | merge to `main` | publish a GitHub Release from `main` |
| Approval | none | required reviewer on the `production` environment |
| Amplify app / branch | `forkplan-web-dev` (`d2uc15t23lyyjz`) / `dev` | `forkplan-web-prod` / `prod` |
| IAM role | `forkplan-web-ci-dev-deploy` | `forkplan-web-ci-prod-deploy` |
| GitHub environment | `dev` | `production` |

Every PR runs `ci.yml` (build and audit). A merge to `main` deploys to dev. When dev looks good, release it:

```
gh release create v1.0.0 --target main --generate-notes
```

`release.yml` then:
1. **check**: fails unless the tag is `vX.Y.Z` and its commit is on `main`, then builds and runs `npm audit`. Pre-releases are skipped.
2. **deploy**: waits for approval on the `production` environment, then:
   - checks the production variables are set, and that `FORKPLAN_API` is not a `/dev` stage;
   - builds with the production `VITE_IMAGE_BASE`;
   - sets the Amplify `/api/<*>` rewrite to `FORKPLAN_API`, so the backend URL lives in one place (the GitHub variable);
   - deploys to the Amplify `prod` branch and waits for it;
   - smoke-tests that the site serves the new build;
   - attaches `forkplan-web-vX.Y.Z.zip` to the GitHub Release.

## One-time setup

### 1. Production backend API
Today the only backend is `forkplan-api-dev` (`kt7490x9c3`, stage `dev`). Production needs its own API (a separate stack, or at least a `prod` stage with its own data and Cognito pool). The workflow refuses to deploy while `FORKPLAN_API` points at a `/dev` stage.

### 2. Create the prod Amplify app
```
ENV_NAME=prod FORKPLAN_API=https://<prod-api>/<stage> bash deploy.sh
```
This creates `forkplan-web-prod`, branch `prod`, stage `PRODUCTION`, with the `/api` proxy and SPA rewrite rules, does a first deploy from your machine, and writes the app ID to `.amplify-app-id.prod`.
Consider `BASIC_AUTH="user:password"` until launch. Add your custom domain in the Amplify console (Hosting → Custom domains).

### 3. Create the prod IAM role
The GitHub OIDC provider already exists. Replace `<PROD_APP_ID>`.

```
cat > trust-prod.json <<'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Allow",
 "Principal":{"Federated":"arn:aws:iam::975046659930:oidc-provider/token.actions.githubusercontent.com"},
 "Action":"sts:AssumeRoleWithWebIdentity",
 "Condition":{"StringEquals":{
  "token.actions.githubusercontent.com:aud":"sts.amazonaws.com",
  "token.actions.githubusercontent.com:sub":"repo:kevin-mason-wfh/forkplan-react:environment:production"}}}]}
EOF

cat > policy-prod.json <<'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Allow",
 "Action":["amplify:CreateDeployment","amplify:StartDeployment","amplify:GetJob","amplify:GetBranch",
           "amplify:GetApp","amplify:UpdateApp"],
 "Resource":["arn:aws:amplify:eu-west-2:975046659930:apps/<PROD_APP_ID>",
             "arn:aws:amplify:eu-west-2:975046659930:apps/<PROD_APP_ID>/*"]}]}
EOF

aws iam create-role --role-name forkplan-web-ci-prod-deploy --assume-role-policy-document file://trust-prod.json
aws iam put-role-policy --role-name forkplan-web-ci-prod-deploy --policy-name amplify-deploy-prod --policy-document file://policy-prod.json
rm trust-prod.json policy-prod.json
```

The role can only be assumed by jobs running in the `production` environment, and only touches the prod Amplify app.

### 4. GitHub environment `production`
```
gh api -X PUT repos/kevin-mason-wfh/forkplan-react/environments/production
gh variable set AMPLIFY_APP_ID      -e production -b <PROD_APP_ID>
gh variable set AWS_DEPLOY_ROLE_ARN -e production -b arn:aws:iam::975046659930:role/forkplan-web-ci-prod-deploy
gh variable set FORKPLAN_API        -e production -b https://<prod-api>/<stage>
gh variable set VITE_IMAGE_BASE     -e production -b https://<prod-image-cdn>
gh variable set SITE_URL            -e production -b https://<your-domain>   # optional; default is the amplifyapp.com URL
```

Then in Settings → Environments → `production`:
- **Required reviewers**: you. Tick "Prevent self-review" only if there is a second reviewer.
- **Deployment branches and tags**: selected; add tag rule `v*` (releases) and branch rule `main` (manual redeploy and rollback runs start from `main`).

### 5. Repo protection
- Ruleset on `main`: require a PR and the `CI / build` check to pass.
- Tag ruleset on `v*`: restrict creation, update and deletion to admins.

### 6. First release
Check dev, then `gh release create v1.0.0 --target main --generate-notes`, approve the deployment in the Actions tab, and smoke-test the prod URL (sign in, load recipes, images).

## Rollback
Actions → **Release (production)** → Run workflow (branch `main`) → enter an earlier tag such as `v1.0.0`. It goes through the same approval and redeploys that release's code.
For an instant rollback without a rebuild, redeploy an earlier job of the `prod` branch in the Amplify console.
