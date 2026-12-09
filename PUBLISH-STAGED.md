# Publish Checklist (Staged, Not Run)

This repository is staged locally on branch `feat/phase3-bespoke`. Nothing below has been executed. Run the commands in order from this directory after a final read of `README.md`.

## 1. Preflight

```bash
wc -l README.md                                   # must print 65 or fewer
git log --format='%an <%ae>' | sort -u            # must show only the noreply author
python3 ../mikedominic-portfolio-hub/scripts/verify_claims.py
python3 ../mikedominic-portfolio-hub/scripts/check_confidentiality.py
```

## 2. Create the profile repository and push `main`

GitHub shows a profile README when the repository name matches the account name and the repository is public.

```bash
git switch -c main
gh repo create MikeDominic92/MikeDominic92 --public \
  --description "Profile README for Michael Hoang" \
  --source . --remote origin
git push -u origin main
gh api repos/MikeDominic92/MikeDominic92/license --jq .license.spdx_id   # expect "MIT"
```

## 3. Update the public profile fields

```bash
gh api -X PATCH /user \
  -f name='Michael Hoang' \
  -f location='Philadelphia, PA (Remote US)' \
  -f company='' \
  -f blog='https://mikedominic-portfolio-26.netlify.app'
```

## 4. Pin the six flagship repositories

GitHub exposes no public API mutation for profile pins, so this step is manual: open `https://github.com/MikeDominic92`, choose **Customize your pins**, and select these six in this order:

1. `triage-sql-knowledge-plane` (ResolveGraph)
2. `onboard-bridge-workbench` (OnboardBridge)
3. `agentic-iam-grc-control-plane` (AegisJIT)
4. `people-ops-mcp-orchestrator` (GuardFlow)
5. `vendor-audit-evidence-pipeline` (VendorAuditAI)
6. `gateway-pulse-eval-observatory` (GatewayPulse)

Confirm the result with a read-only query:

```bash
gh api graphql -f query='
  query { user(login: "MikeDominic92") { pinnedItems(first: 6, types: REPOSITORY) {
    nodes { ... on Repository { name } } } } }' --jq '.data.user.pinnedItems.nodes[].name'
```

## 5. Post-publish checks

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://github.com/MikeDominic92   # expect 200
gh api repos/MikeDominic92/MikeDominic92/readme --jq .name                    # expect README.md
```

Open the profile in both Light and Dark GitHub themes and confirm the systems card switches with the theme.
