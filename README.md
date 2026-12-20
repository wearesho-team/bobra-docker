# Bobra Docker
Dockerfile and resources for Bobra docker base images.

## Requirements
Images are published as multi-arch (`linux/amd64` + `linux/arm64`) manifest lists,
so the same tag works on x86 servers and on Apple Silicon. Building them needs a
`bobra` buildx builder that handles both architectures, set up once on the build
machine in one of the two ways below.

### Native builders (recommended for releases)
One machine per architecture, e.g. an x86 and a Graviton (arm64) EC2 instance.
buildx sends each platform to the node that runs it natively and merges the
results into one manifest list, so `./build` is used exactly as before, and the
arm64 build takes about as long as the amd64 one.

Each node only needs Docker and non-interactive SSH access (key auth, host key
already accepted) as a user in the `docker` group. `./build` keeps running on the
release machine: it sends the build context to the nodes, and pushes use the
release machine's `docker login`.
```bash
docker context create bobra-amd64 --docker host=ssh://builder@x86.example.com
docker context create bobra-arm64 --docker host=ssh://builder@arm64.example.com
docker buildx rm bobra  # if an emulation builder exists
docker buildx create --name bobra --node bobra-amd64 --platform linux/amd64 bobra-amd64
docker buildx create --name bobra --append --node bobra-arm64 --platform linux/arm64 bobra-arm64
docker buildx inspect --bootstrap bobra  # each node marks its platform with "*"
```
If the release machine is x86 itself, it can serve as the amd64 node: leave out
the `bobra-amd64` context (create that node without a context argument) and only
add the arm64 machine.

The build cache stays on the nodes' disks, so the instances can be stopped
between releases and started again for the next one.

### QEMU emulation
Without an arm64 machine, arm64 is emulated on the x86 host. This is roughly
10-20x slower than native: compiling PHP takes over an hour.
```bash
# QEMU emulation for foreign architectures
docker run --privileged --rm tonistiigi/binfmt --install arm64
# builder able to handle more than one platform
docker buildx create --name bobra --driver docker-container --bootstrap
```
The `tonistiigi/binfmt` registration is lost on reboot. Install `qemu-user-static`
and `qemu-user-static-binfmt` from the distribution repositories to make it stick.

## Building
Build all projects
```bash
./build
# or build & publish
PUBLISH=1 ./build
```
Build specified project
```bash
./build backend
```
Without `PUBLISH`, only the host architecture is built and the image is loaded
into the local docker store. With `PUBLISH`, every architecture is built and
pushed straight to the registry - a multi-arch image cannot exist locally, so
nothing is left behind on the build machine.

`php` and `php/debug` share one PHP compile per architecture through the
builder's cache: whichever of them is built second on the same builder only adds
its own layers on top.

### Options
| Variable | Default | Description |
| --- | --- | --- |
| `PUBLISH` | unset | Build every architecture and push. `force` republishes an existing tag. |
| `PLATFORMS` | `linux/amd64,linux/arm64` | Architectures to publish. Overridden per image by `platforms` in its `meta.json`. |
| `BUILDER` | `bobra` | Buildx builder to use. |
| `ARCH` | unset | With `PUBLISH`: build only `amd64` or `arm64` and push it as `<tag>-<arch>` (see [CI releases](#ci-releases)). |
| `MERGE` | unset | With `PUBLISH`: combine the `<tag>-<arch>` images into `<tag>` (see [CI releases](#ci-releases)). |
| `CPU_MARCH_AMD64` | `x86-64-v3` | Baseline x86 instruction set for nginx. |
| `CPU_MARCH_ARM64` | `armv8-a` | Baseline arm64 instruction set for nginx. |
| `CPU_FLAGS` | unset | Replaces both baselines, e.g. `-march=native` for a single-host build. |

Note that `-march=native` produces an image that only runs on the CPU that built
it, which is why it is not the default.

## Static sites
`bobra/nginx:<tag>-static` ([nginx/static](./nginx/static)) is the nginx image
serving the files in `/static` through [static.conf](./nginx/config/static.conf):
long-lived caching for hashed assets, revalidated HTML and JSON, and an SPA
fallback to `index.html`. A site's `Dockerfile` copies its build output in:
```dockerfile
FROM bobra/nginx:1.31.11.1-static
COPY . /static/
```
A site under a base path copies its files there and points the fallback at its
`index.html`; `static-fallback` takes any other fallback page the same way:
```dockerfile
FROM bobra/nginx:1.31.11.1-static
COPY . /static/pa/
RUN static-fallback /pa/index.html
```
It fails the build if `static.conf` changed shape or the result does not pass
`nginx -t`. Both tags are built from the same compile, so bump
`nginx/meta.json` and `nginx/static/meta.json` together.

## CI releases
Releases normally run in AWS CodePipeline, defined in [ci/pipeline.yml](./ci/pipeline.yml).
A push to `master` that touches a `meta.json` starts it; images whose tag is
already published are skipped, so only bumped tags are built.
1. **Build**: two CodeBuild projects, one x86 and one ARM, run
   `PUBLISH=1 ARCH=<arch> ./build` in parallel and push `<repo>:<tag>-<arch>`.
2. **Publish**: `PUBLISH=1 MERGE=1 ./build` combines them into the multi-arch
   `<repo>:<tag>` (and `:latest`) without rebuilding anything.

To rerun, use "Release change" on the pipeline; set the `PUBLISH` variable to
`force` to republish existing tags. A failed Build action can be retried alone.

Deploy or update the stack (needs a Secrets Manager secret with JSON keys
`username` and `token` of a Docker Hub account that can push to `bobra/*`):
```bash
aws cloudformation deploy --stack-name bobra-docker \
    --template-file ci/pipeline.yml --capabilities CAPABILITY_IAM \
    --parameter-overrides DockerHubSecretArn=<secret arn> [ConnectionArn=<connection arn>]
```
Without `ConnectionArn` the stack creates a GitHub connection, which stays pending
until approved once in the console (Developer Tools → Connections). When
approving, install the AWS Connector app on the organization with access to this
repository only. The pipeline does not update itself: deploy again after
changing `ci/pipeline.yml`. The buildspecs are read from the commit being built.

## Pull request builds
The [Build](.github/workflows/build.yml) workflow builds every image a pull
request touches, natively on amd64 and arm64 GitHub runners. Nothing is pushed.
A change to `build` or to the workflow builds all of them.

## Vulnerability scan
The [Scan](.github/workflows/scan.yml) workflow checks the published images (at
the tags in `meta.json`) with Trivy every day. For each image with HIGH or
CRITICAL vulnerabilities that have a fix, it keeps an issue labelled
`vulnerabilities` open, comments when the findings change, and closes it once the
image is clean. Since the packages come from Alpine, an image can need a
rebuild with a new revision tag even when no version in this repository changes.

Each of those changes also sends a Telegram notice tagged `security`, with a
button that opens the issue. It needs the repository secrets
`TELEGRAM_BOT_API_KEY` and `TELEGRAM_CHAT_ID`; without them nothing is sent.
`tag.security:<topic id>` in the repository variable `TELEGRAM_THREAD_MAP`
sends the notices to their own forum topic.

## Updates
[Renovate](https://docs.renovatebot.com/) checks every pinned version once a
day ([workflow](.github/workflows/renovate.yml), [config](renovate.json)) and
keeps a "Dependency Dashboard" issue listing what it found:
- patch releases (PHP, composer, nginx, xdebug) and rebuilt base images (a new
  `composer` digest, a new ngx_brotli commit) get a PR right away;
- minor and major releases (PHP 8.6, Alpine 3.24, ...) wait on the dashboard
  until their checkbox is ticked;
- the actions and images used by the workflows are updated in one PR on
  Mondays, with releases at least a week old.

Each PR also gives the image its new tag and is built by the
[Build](.github/workflows/build.yml) workflow. Merging it publishes the new
tag (see [CI releases](#ci-releases)).

Versions that are not in a `FROM` line are found through the `# renovate:`
comments in the Dockerfiles.

### Tags
A release skips an image whose tag is already published, so every change to an
image needs a new tag in its `meta.json`. `./sync` sets it, and Renovate runs
it on every update branch. After editing a Dockerfile or config by hand, run it
before committing:
```bash
./sync
```
An image whose files changed since the last commit gets the new upstream
version as its tag (nginx `1.31.11` -> `1.31.12`). If only something else
changed, it gets the next revision of its tag (`1.31.12` -> `1.31.12.1`). A tag
already changed by hand is kept. bobra/php and its `-debug` variant always get a
new tag together, and so do bobra/nginx and its `-static` variant.
bobra/php-composer is tagged with the PHP version inside the composer image.
`./sync` also updates the sha256 of the xdebug tarball when its version changes.

### Review notices
The [Review notice](.github/workflows/review-notice.yml) workflow sends a
Telegram notice when a bot opens a pull request, with a button that opens it.
Pull requests opened by people, drafts and forks send nothing.

It needs the repository secrets `TELEGRAM_BOT_API_KEY` and `TELEGRAM_CHAT_ID`;
without them the workflow passes and sends nothing. The optional repository
variable `TELEGRAM_THREAD_MAP` picks a forum topic, e.g. `tag.review:55`. See
[telegram-notify-deploy](https://github.com/horat1us-oss/release-utils/blob/master/docs/telegram-notify.md).

### Setup
Renovate pushes with a GitHub App token: PRs pushed with the workflow's own
`GITHUB_TOKEN` would not trigger the Build workflow.
1. Create a GitHub App with webhooks disabled and these repository
   permissions: Checks, Commit statuses, Contents, Issues, Pull requests and
   Workflows set to read and write (Metadata stays read-only).
2. Install it on this repository.
3. Add the app's Client ID as the `RENOVATE_CLIENT_ID` repository variable and
   one of its private keys as the `RENOVATE_PRIVATE_KEY` repository secret.
4. Run the Renovate workflow once by hand (Actions -> Renovate -> Run workflow)
   to create the Dependency Dashboard.

## Contents
- [php](./php) - PHP Image for Bobra Backend
- [nginx](./nginx) - Nginx Image using php-fpm for Bobra Backend
- [nginx/static](./nginx/static) - Nginx Image serving a static site or SPA
- [php-composer](./php/composer) - PHP Composer Image for dependencies installation using stage builds 

## Author
- [Alexander <Horat1us> Letnikow](mailto:reclamme@gmail.com)

## License
Proprietary
