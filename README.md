# PyPI in Docker Sandboxes

Check Python release metadata. This local kit allows HTTPS to pypi.org. Existing sandbox rules still apply. The network policy permits writes.

From this directory with Display enabled, run

```sh
sbx kit validate ./pypi &&
sbx create codex --name preview-pypi --display --skills off --kit-arg automation=off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.7 --kit ./pypi &&
sbx run --name preview-pypi
```

For an existing sandbox, run only the last line. Manual mode leaves browsing to you. Codex retains shell access to the profile. Only sign in if you trust the agent and kits with the session. Keep credentials and verification codes out of chat.

## Manual check

Start at [PyPI](https://pypi.org/project/docker/). Open Release history, select a previous release and check that its version and date change. Inspect the file list without downloading anything.

Check the exact project name and selected version. Distinguish prereleases and yanked versions from stable releases. Cite version-specific project pages and report missing metadata explicitly. Do not install or run packages. Package file hosting and external project sites are outside this kit. If a client challenge appears, leave verification to the user.

For a synthesis test, paste relevant public excerpts and links into chat with this prompt.

> Compare the two latest stable docker releases on PyPI. Link each version and list release dates, Python requirements and available wheel types.

## Release status

Experimental. Anonymous HTTP checks covered the entry page or service. Account verification, challenges and session persistence still need interactive testing. Report issues with the step and hostname only. Keep credentials, cookies and redirect URLs private.
