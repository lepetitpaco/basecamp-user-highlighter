# Publishing to the stores

Pushing a tag `vX.Y.Z` runs [`.github/workflows/release.yml`](.github/workflows/release.yml). It makes the GitHub release with both zips, then sends them to Firefox Add-ons and the Chrome Web Store. Firefox and Chrome then update their users by themselves once the store has reviewed the version.

A store whose secrets are missing is skipped with a notice in the run, not failed: you can set up one store at a time.

## One-time setup

Secrets go in the repository: **Settings → Secrets and variables → Actions → New repository secret**.

### Firefox Add-ons

1. Sign in on [addons.mozilla.org](https://addons.mozilla.org) with the account that owns the add-on.
2. Open **Developer Hub → Manage API Keys** ([direct link](https://addons.mozilla.org/developers/addon/api/key/)) and generate credentials.
3. Add two secrets:

   | Secret | Value |
   | --- | --- |
   | `AMO_JWT_ISSUER` | JWT issuer (looks like `user:12345:678`) |
   | `AMO_JWT_SECRET` | JWT secret |

The add-on ID stays `basecamp-highlight@addon.local` (in `manifest-firefox.json`): changing it would cut existing users off from updates.

### Chrome Web Store

The API can't create an item: **the first version is uploaded by hand**.

1. **First upload.** In the [Chrome Web Store developer dashboard](https://chrome.google.com/webstore/devconsole), add a new item with `packages/basecamp-user-highlighter-chrome.zip` (from `scripts/package.sh` or the GitHub release), fill in the listing from [`store/CHROME.md`](store/CHROME.md) and submit it.
2. **Enable the API.** In the [Google Cloud console](https://console.cloud.google.com), create or pick a project, search for **Chrome Web Store API** and enable it.
3. **Service account.** In **IAM & Admin → Service accounts**, create one. It needs no role. Open it, **Keys → Add key → Create new key → JSON**: a `.json` file downloads. Keep it out of the repository.
4. **Give it access to the store.** In the developer dashboard, **Account** section, add the service account's email (`…@….iam.gserviceaccount.com`). One service account per publisher.
5. **Find the IDs.**
   - Publisher ID: dashboard, **Publisher → Settings**.
   - Extension ID: the 32 letters on the item's **Package** tab.
6. Add three secrets:

   | Secret | Value |
   | --- | --- |
   | `CWS_SERVICE_ACCOUNT_KEY` | the whole content of the JSON key file |
   | `CWS_PUBLISHER_ID` | publisher ID |
   | `CWS_EXTENSION_ID` | extension ID |

Then delete the JSON file from your computer.

## Releasing a version

1. Bump `"version"` in `manifest.json`, `manifest-chrome.json` and `manifest-firefox.json`, and add a `## X.Y.Z` section to [`CHANGELOG.md`](CHANGELOG.md). The workflow refuses the tag otherwise, before sending anything.
2. Merge into `main`.
3. Tag and push:

   ```sh
   git switch main && git pull
   git tag v1.2.3
   git push origin v1.2.3
   ```

4. Follow the run in the **Actions** tab:
   - **package**: checks, zips, GitHub release (notes = the changelog section).
   - **firefox**: sent to AMO for review, doesn't wait for it. Status on the add-on's page in the Developer Hub.
   - **chrome**: uploaded and submitted for review. Status in the developer dashboard.

## When it fails

| Message | Cause |
| --- | --- |
| `version X, tag vY` | A manifest wasn't bumped. Fix, merge, then delete and push the tag again: `git push origin :vY && git tag -f vY && git push origin vY`. |
| `no '## X.Y.Z' section` | Missing changelog section. Same fix. |
| `gh release create` fails: release exists | The tag was pushed again after a successful run: delete the GitHub release first. |
| AMO: version already exists | AMO never reuses a version number, even a deleted one: bump the version. |
| Chrome 401 / 403 | Key or service account wrong, API not enabled, or the email not added in the dashboard's Account section. |
| Chrome 400 on upload | Version not higher than the one in the store, or the item is still in review. |
