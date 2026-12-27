# Tone Tower dev site

This is only the test site. To play Tone Tower, go to **https://tonetower.github.io/**.

This repository publishes one branch of [tonetower.github.io](https://github.com/tonetower/tonetower.github.io) to https://tonetower.github.io/dev/ so it can be tried on real devices before merging. The code itself lives in that repository.

## Choose what is on dev

- Change the branch name in `branch.txt` on `main`. The site updates by itself.
- Or open **Actions → Publish a branch to dev → Run workflow**. Leave the branch empty to publish the one in `branch.txt` again, or type another one.

New commits on the chosen branch are not picked up automatically; run the workflow again.

https://tonetower.github.io/dev/version.txt shows which branch and commit is on the site.

## Good to know

- Dev shares its web address with the live game, so runs played here count in the same browser saves.
- Visit statistics are turned off in dev builds.
- The test suite does not run here. It runs on pull requests in the main repository.
