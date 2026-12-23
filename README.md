# Cookiecutter

Container images with [Cookiecutter](https://github.com/cookiecutter/cookiecutter), which generates projects from templates. A template is a Git repository, a zip file or a directory with a `cookiecutter.json` that lists the values to ask for, and files whose names and contents are Jinja templates. Cookiecutter is installed from PyPI into a virtual environment on Ubuntu or Alpine, together with git, which it uses to fetch templates. The default image adds the OpenSSH client, for templates in Git repositories reached over SSH. The images are rebuilt when Cookiecutter publishes a release and when the base image changes, for `linux/amd64` and `linux/arm64`.

This is an unofficial build, not affiliated with or endorsed by the Cookiecutter project. Report problems with the image in this repository and problems with Cookiecutter itself in the [Cookiecutter issue tracker](https://github.com/cookiecutter/cookiecutter/issues).

## Quick start

Generate a project in the current directory from a template on GitHub, answering its questions in the terminal:

```sh
docker run --rm -it --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/cookiecutter gh:<owner>/<template>
```

The template names the new directory, usually after one of your answers. `gh:<owner>/<template>` is short for `https://github.com/<owner>/<template>.git`, and `gl:` does the same for GitLab. Cookiecutter uses the newest commit of the template's default branch, also when the template has tags; `--checkout` (`-c`) selects a tag, branch or commit.

Without a terminal, for example in CI, `--no-input` takes the default of every question, and `name=value` arguments after the template replace single defaults:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/cookiecutter --no-input -c <tag> gh:<owner>/<template> project_name="My Project"
```

A name that is not in the template's `cookiecutter.json` is ignored without a message. `--output-dir` (`-o`) selects another directory for the project, and `--overwrite-if-exists` (`-f`) writes into a project directory that already exists, which is an error otherwise.

Cookiecutter generates a project once and does not update it when the template changes. Copier can do that, with templates in its own format; its images are in [randomcontainers/copier](https://github.com/randomcontainers/copier).

## Where templates come from

- A directory under `/work`, such as `./my-template`.
- A Git URL. Cookiecutter recognizes one by the text `git` in it; put `git+` in front of any other, as in `git+https://example.com/<owner>/<template>` or `git+file:///work/<template>`.
- A `.zip` file under `/work` or at an `http://` or `https://` URL. For an encrypted one, pass the password with `-e COOKIECUTTER_REPO_PASSWORD`.

`--directory` selects a template in a subdirectory of the repository.

Mercurial is not in the image, so `hg+` URLs do not work. `bb:<owner>/<template>` does not either, because Cookiecutter takes a Bitbucket URL without `git` in it for a Mercurial repository; `bb:<owner>/<template>.git` works.

`GIT_CONFIG_SYSTEM` points git at `/usr/local/etc/gitconfig`, which adds `/work` and `/work/*` to `safe.directory`, so git can clone a template repository mounted at `/work` or below it whatever UID owns it. Pass `-e GIT_CONFIG_NOSYSTEM=1` to turn the setting off. git does not read `/etc/gitconfig`; for other system settings, mount a file at `/usr/local/etc/gitconfig` that keeps the two `safe.directory` lines, or use `GIT_CONFIG_GLOBAL`.

## Hooks and trust

A template can contain hooks, programs that run before the questions and before and after the project is generated. Cookiecutter runs them without asking. `--accept-hooks ask` asks first, and `--accept-hooks no` leaves them out, but a template can still run code of its own through Jinja, for example with an extension in its repository. Use only templates you trust, and mount only the directory the project goes into.

Hooks run inside the container, so they can use only what the image has: `sh`, git and `python3`. Python hooks run with the interpreter of Cookiecutter's virtual environment and can import its packages, such as requests and PyYAML. Hooks written for `bash` work on Ubuntu but not on Alpine.

## Your own configuration

Cookiecutter keeps cloned templates and the answers of the last run in the home directory by default, and a UID set with `--user` usually has none. `COOKIECUTTER_CONFIG` therefore points to `/usr/local/etc/cookiecutterrc`, which puts both under `/cache`. A configuration file of your own replaces that file, so keep its two settings in yours:

```yaml
cookiecutters_dir: /cache/cookiecutters
replay_dir: /cache/cookiecutter_replay
default_context:
  full_name: Jane Doe
  github_username: janedoe
abbreviations:
  work: https://git.example.com/{0}.git
```

```sh
docker run --rm -it --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  -v "$PWD/cookiecutterrc:/usr/local/etc/cookiecutterrc:ro" \
  ghcr.io/randomcontainers/cookiecutter work:<owner>/<template>
```

`--config-file` works too. With a file that lacks the two settings, or with `--default-config`, Cookiecutter stops with `Unable to create directory` unless the UID has a home directory it can write to.

## Templates over SSH

The default image has the OpenSSH client, and git uses it for URLs such as `git@github.com:<owner>/<template>.git` and `ssh://`. Pass your ssh-agent, and a `known_hosts` file through `GIT_SSH_COMMAND`, because ssh does not find your `~/.ssh` in the container:

```sh
docker run --rm -it --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  -v "$SSH_AUTH_SOCK:/agent.sock" -e SSH_AUTH_SOCK=/agent.sock \
  -v "$HOME/.ssh/known_hosts:/known_hosts:ro" -e GIT_SSH_COMMAND='ssh -o UserKnownHostsFile=/known_hosts' \
  ghcr.io/randomcontainers/cookiecutter git@github.com:<owner>/<template>.git
```

On Docker Desktop, mount `/run/host-services/ssh-auth.sock` instead of `$SSH_AUTH_SOCK`. To use a key file instead of the agent, mount it and add `-i <path in the container>` to `GIT_SSH_COMMAND`. `ssh` works for any UID given with `--user`; [randomcontainers/openssh-client](https://github.com/randomcontainers/openssh-client) explains how.

## Network and the cache

Cookiecutter needs the network only to fetch templates. It clones or downloads them to `/cache/cookiecutters` and writes the answers of each run to `/cache/cookiecutter_replay/<template>.json`. Both are removed with the container. To keep them between runs, put `/cache` in a volume:

```sh
docker run --rm -it --user "$(id -u):$(id -g)" -v "$PWD:/work" -v cookiecutter-cache:/cache \
  ghcr.io/randomcontainers/cookiecutter gh:<owner>/<template>
```

Then `--replay` generates the project again with the answers of the last run, and `--list-installed` lists the clones. When a clone exists, Cookiecutter asks whether to download the template again; with `--no-input` it always does.

git checks HTTPS certificates against the distro's CA store, and Cookiecutter downloads zip files with requests, which uses the certificates of the certifi package. Behind a proxy that re-signs HTTPS with a company CA, add that CA to the store in an image built on `slim`, and set `REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt` for zip files.

## What is in the image

- `cookiecutter` in `/usr/local/bin`, linked from a virtual environment in `/usr/local/lib/cookiecutter` that uses the distro's `python3`.
- Its dependencies, installed from `requirements.lock`: Jinja2, which renders the templates, click, rich, requests, PyYAML, arrow and python-slugify for the `now` tag and the `slugify` filter, binaryornot and the packages these need.
- pip, which stays in the virtual environment.
- git from the distro. On Ubuntu it brings Perl with it.
- `cookiecutterrc` and `gitconfig` in `/usr/local/etc`, described above.
- In the default image, the OpenSSH client (`ssh`, `scp`, `ssh-add`, `ssh-agent`, `ssh-keygen` and the other client programs) in `/usr/local`, from [randomcontainers/openssh-client](https://github.com/randomcontainers/openssh-client).

## Default or slim

Use the default image (`latest`) for general work: it can fetch templates over HTTPS and over SSH. `slim` has Cookiecutter and git without the OpenSSH client, which is enough for templates over HTTPS and in local directories. Use it as the base for your own image.

The default image is also published as `ghcr.io/randomcontainers/cookiecutter-openssh-client`, built in the [cookiecutter-openssh-client](https://github.com/randomcontainers/cookiecutter-openssh-client) repository with the same contents and a different digest.

## Tags

`<version>` is a Cookiecutter release such as `2.7.1`. `<minor>` and `<major>` are its shorter forms, `2.7` and `2`, and follow the newest release in that series. Only the newest release is built, so `<minor>` stops moving when the next minor release comes out.

| Default (with the OpenSSH client) | Slim | Base |
|---|---|---|
| `latest`, `<version>`, `<minor>`, `<major>` | `slim`, `<version>-slim`, `<minor>-slim`, `<major>-slim` | Ubuntu |
| `ubuntu`, `<version>-ubuntu`, `<minor>-ubuntu`, `<major>-ubuntu` | `slim-ubuntu`, `<version>-slim-ubuntu`, `<minor>-slim-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04` | `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `<version>-alpine`, `<minor>-alpine`, `<major>-alpine` | `slim-alpine`, `<version>-slim-alpine`, `<minor>-slim-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24` | `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current Cookiecutter version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are built natively on GitHub-hosted runners, without emulation. The same `requirements.lock` is installed on all four combinations of distro and architecture. Cookiecutter and most of its dependencies are pure Python; PyYAML, MarkupSafe and charset-normalizer come as glibc (`manylinux`) wheels on Ubuntu and musl (`musllinux`) wheels on Alpine.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. Cookiecutter writes the project with the UID it runs as, so run it as your own user:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

A local template and the project must both be under `/work`, or in other mounted directories, because Cookiecutter sees only the container's file system.

## Extending the slim image

Use a `slim` tag as the base for your own image. `slim`, `slim-ubuntu` and `slim-alpine` follow new Cookiecutter releases and are rebuilt when its locked Python dependencies or the distro change. Cookiecutter runs from a virtual environment in `/usr/local/lib/cookiecutter`; the `python3` on `PATH` is the distro's interpreter and cannot import Cookiecutter. A template can name Jinja extensions from other Python packages under `_extensions` in its `cookiecutter.json`, and they must be installed into that environment. This adds jinja2-time, which many older templates name:

```dockerfile
FROM ghcr.io/randomcontainers/cookiecutter:slim-ubuntu@sha256:...
USER root
RUN /usr/local/lib/cookiecutter/bin/pip install --no-cache-dir jinja2-time
USER 1000:1000
```

The same works on `slim-alpine`. For tools that hooks run, install distro packages as root with `apt-get install` or `apk add --no-cache`. The distro packages Cookiecutter needs are listed in `/usr/local/share/randomcontainers/cookiecutter/runtime-deps`. The entrypoint is `["tini", "--", "cookiecutter"]`; set your own `ENTRYPOINT` if your image runs a script. To pick up new Cookiecutter releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/cookiecutter:latest \
  --repo randomcontainers/cookiecutter --signer-repo randomcontainers/ci
```

Each image also has a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures:

```sh
cosign verify ghcr.io/randomcontainers/cookiecutter:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/cookiecutter
```

Images from `ghcr.io/randomcontainers/cookiecutter-openssh-client` are built in [randomcontainers/cookiecutter-openssh-client](https://github.com/randomcontainers/cookiecutter-openssh-client), so use `randomcontainers/cookiecutter-openssh-client` in `--repo` and `--certificate-github-workflow-repository`.

Each platform image also carries an SPDX SBOM that lists the distro and Python packages in it with their versions:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/cookiecutter:latest --format '{{ json .SBOM }}'
```

Cookiecutter and its Python dependencies are installed from [`requirements.lock`](requirements.lock), which pins every package to a version and its SHA-256 hashes, and pip refuses anything else. The URL and hash of each installed wheel are in `/usr/local/share/randomcontainers/cookiecutter/source`, and the installed versions in `buildinfo` next to it.

## Updates

The project checks [Cookiecutter on PyPI](https://pypi.org/project/cookiecutter/) several times a day. A release is picked up once it is 24 hours old and PyPI holds a provenance attestation showing it was published from the [cookiecutter/cookiecutter](https://github.com/cookiecutter/cookiecutter) repository. The new version and a regenerated `requirements.lock` are then committed together and the images are rebuilt. Only the newest release is built; tags of older versions stay as they were last built. Dependency versions in the lock must have been on PyPI for at least a day. The lock is also regenerated weekly at the same Cookiecutter version, so new releases of dependencies such as Jinja2 and requests reach the current tags between Cookiecutter releases. When a new lock changes the PyYAML version, the libyaml license files are refreshed in the same commit. If more than versions and checksums changed in them, the update, including a new Cookiecutter release, waits until someone has read the changes and refreshed them by hand (see [Building](#building)).

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes, the default ones when a new OpenSSH client image is published, and all of them at least every 7 days, so distro security fixes reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim --build-arg VERSION=<version> -t cookiecutter:local .
```

Use `Dockerfile.alpine` for the Alpine image. `<version>` must be the version pinned in `requirements.lock`; the build stops otherwise. The default image is generated from the `combos` entry in `package.yml` by [randomcontainers/ci](https://github.com/randomcontainers/ci).

The command that produced `requirements.lock` is on its second line; it resolves for Python 3.14, the version on both bases. To regenerate the lock at the version in `package.yml`, run `rc lock requirements.lock` in this directory. `rc` is the command-line tool of randomcontainers/ci, and it needs uv on `PATH`. If a new lock changes the PyYAML version, run `python3 scripts/bundled-licenses.py` to refresh `licenses/`. The build fails until those files match the installed PyYAML.

## Licenses

Cookiecutter is released under the [BSD-3-Clause license](https://github.com/cookiecutter/cookiecutter/blob/main/LICENSE). The image adds its Python dependencies: click, idna, Jinja2 and MarkupSafe (BSD-3-Clause), python-dateutil (BSD-3-Clause, newer parts also Apache-2.0), Pygments (BSD-2-Clause, with one lexer under Apache-2.0), arrow, requests and tzdata (Apache-2.0), certifi (MPL-2.0), urllib3 (MIT, with one file under PSF-2.0), and binaryornot, charset-normalizer, markdown-it-py, mdurl, python-slugify, PyYAML and rich (MIT). It also has pip (MIT), which includes packages under the Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, MIT, MPL-2.0 and PSF-2.0 licenses. The complete SPDX expression is in the image's `org.opencontainers.image.licenses` label, and each package's license files are in `/usr/local/share/randomcontainers/cookiecutter/licenses/`.

text-unidecode, which python-slugify uses to turn accented and non-Latin letters into ASCII, is offered under the GNU General Public License or the Artistic License. These images use it under the Artistic License (Artistic-1.0-Perl), whose text is in the package's license file. It is installed unmodified.

PyYAML's extension module links a static build of libyaml (MIT). The PyYAML wheel includes only PyYAML's own license, so this repository adds libyaml's license file in [`licenses/`](licenses/), and the image has it in `/usr/local/share/randomcontainers/cookiecutter/licenses/PyYAML/bundled/libyaml/`. The `SOURCES` file there names the PyYAML source release and the libyaml source archive with their SHA-256.

git, Python and the other packages from Ubuntu or Alpine keep their own licenses. The SBOM lists them. The default image adds the OpenSSH client (`SSH-OpenSSH AND MIT`); see [randomcontainers/openssh-client](https://github.com/randomcontainers/openssh-client#licenses) for its sources and license files.

The files in this repository are available under the MIT license, see [LICENSE](LICENSE), except the license texts in `licenses/`, which keep their own terms.

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
