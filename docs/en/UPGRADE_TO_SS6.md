# Upgrading to Silverstripe CMS 6

## Requirements

### ⚠️ BREAKING CHANGE: Silverstripe 4 and 5 are no longer supported

The `silverstripe/framework` constraint in `composer.json` changed from `^4 || ^5` to `^6.0`.

- Upgrade your project to Silverstripe CMS 6 before installing this version of the module.
- Projects on SS4 or SS5 must stay on the previous release of this module.
- `guzzlehttp/guzzle` stays at `^7`. No change needed.

## Code changes

No PHP, template, or client asset changes were required. The upgrade review found no SS5-only code in `src`, `tests`, templates or client assets.

**🚨 CRITICAL REVIEW REQUIRED: The review that found nothing to change was a manual check, not a test run. Run your own test suite and try the field in the CMS (including the YouTube API calls through Guzzle) before releasing.**

## Housekeeping

- `.agents/` is now in `.gitignore`. No action needed.
