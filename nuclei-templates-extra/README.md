# Vendored nuclei detection templates

Templates copied into the baked nuclei set at image build time because they are
not yet in the pinned `NUCLEI_TEMPLATES_VERSION` tag in the root `Dockerfile`.
The Dockerfile asserts each file's SHA-256 and copies it into
`/opt/nuclei-templates` only if the baked set does not already contain it, so
this stays a no-op once upstream ships the template in a later tag.

## CVE-2026-142748.yaml (NemesIIS)

- Detection-only reflected-marker template (injects VB that appends an
  `X-Marker` response header). **No command execution / no weaponized payload.**
- Source: projectdiscovery/nuclei-templates, path `http/cves/2026/CVE-2026-142748.yaml`,
  on `main` at commit 712b9aab3a7cf589b0d04e03227215509770493d (2026-12-10),
  blob bfbd00a6c6a68887f46150a50a201d851ddefec8.
- SHA-256: 08f50d79ce11dc3aeb059d59608d2dda2a7d9f0e5132ef883fb587da0a537edb
- It postdates the v10.5.1 pin, hence vendored. **Remove this file (and the
  Dockerfile COPY/RUN block) once the ARTEX nuclei-templates pin includes it.**

## Keeping this across ARTEX updates

This lives on the local branch `feat/nemesiis-detection` (one commit on top of
`origin/main`), tracking `origin/main`. `update.sh` runs `git pull --ff-only`,
which **cannot fast-forward a branch that carries its own commit** — it will
abort with "diverging branches can't be fast-forwarded" once upstream main moves.
That is the intended guard, not a loss of the template. To update while keeping
the template:

    git fetch origin main
    git rebase origin/main        # replays the template commit onto latest main
    # then rebuild the image so the template is re-baked:
    ./update.sh                   # or: docker compose build artex

The rebase is clean as long as upstream does not edit the same Dockerfile
region; if it does, resolve the conflict (keep the COPY/RUN block). Because the
merge step is a no-op when the baked set already contains the template, you can
also just delete this whole directory + the Dockerfile block the moment a
nuclei-templates release with CVE-2026-142748 becomes the pin.
