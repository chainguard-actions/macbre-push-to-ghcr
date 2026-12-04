<!-- markdownlint-disable -->

# Hardening Report: macbre--push-to-ghcr/v19

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **macbre--push-to-ghcr/v19** was hardened automatically. 23 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps that use version tags instead of full commit SHAs: 'uses: docker/setup-qemu-action@v4' (line 73) and 'uses: docker/setup-buildx-action@v4' (line 78).

Locations:

- `action.yml:73`
- `action.yml:78`

### script-injection (severity: high)

Rule (a): the 'Log in to the Container registry' run block (starting at line 92) puts many ${{ }} expressions straight into the shell script. Examples: '-u "${{ github.actor }}"' (line 96); '${{ github.event_name }}', '${{ github.ref }}' and '${{ github.event.release.tag_name }}' in an echo and in 'export COMMIT_TAG="${{ github.event.release.tag_name }}"'; '${{ github.repository }}'; '--file ${{ inputs.dockerfile }}' (line 183); '--build-arg ${{ inputs.build_arg }}'; '${{ inputs.extra_args }}'; '--platform ${{ inputs.platforms }}'; '${{ inputs.context }}'; and '${{ inputs.repository }}' in several docker build, tag, inspect and push commands. Most of the inputs.* ones are unquoted, so an attacker-controlled input can run arbitrary commands. Rule (b): workflow-controlled env vars are also expanded without quotes: 'for TAG in ${IMAGE_TAG_LIST}; do' (line 136), 'export IMAGE_NAME=$(echo ${IMAGE_NAME} | tr ...)' (line 150), 'if [ -z ${DOCKER_IO_USER} ]; then' (lines 206, 263), and 'docker push docker.io/${IMAGE_NAME}:${TAG}' (line 271). The same unquoted ${IMAGE_NAME} appears in the --tag arguments.

Locations:

- `action.yml:92`
- `action.yml:96`
- `action.yml:136`
- `action.yml:150`
- `action.yml:183`
- `action.yml:206`
- `action.yml:263`
- `action.yml:271`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.repository }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:161`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.repository }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:171`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.dockerfile }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:183`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.build_arg }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:187`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.extra_args }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:190`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.platforms }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:199`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.repository }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:215`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.platforms }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:215`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.platforms }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:218`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.repository }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:221`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.context }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:224`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.repository }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:229`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.dockerfile }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:229`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.context }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:229`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.repository }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:237`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.context }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:239`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.repository }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:248`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.repository }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:251`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.repository }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:254`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.repository }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:256`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.repository }}" appears directly in run: block of step "Log in to the Container registry"; move to env: map

Locations:

- `action.yml:256`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, static-inline-injection

**Notes:**

I pinned docker/setup-qemu-action@v4 to 99012661954931238ded8c8b007157a8430204e1 and docker/setup-buildx-action@v4 to f87e5991a6d7451dcb8d9637bfbc97413f497069. I moved every ${{ }} expression out of the run: script and into env:. That covers github.actor, event_name, ref, release.tag_name and repository, plus the repository, dockerfile, build_arg, extra_args, platforms and context inputs. The script now reads them as quoted shell variables. dockerfile, platforms, context and repository are treated as single values. build_arg and extra_args were pasted into the script directly upstream, so they are split the same quote-aware way with a guarded xargs loop. build_arg keeps its --build-arg prefix, but that prefix is now left out when the input is empty, because upstream's bare --build-arg would have swallowed the next argument. I added quotes to the tag arrays, labels, --tag/push arguments, the DOCKER_IO_USER checks and the IMAGE_NAME lowercasing. One spot is left unquoted on purpose: the image_tag list still splits with an unquoted array assignment (IMAGE_TAG_WORDS=(${IMAGE_TAG_LIST})). That splits and globs exactly as upstream's 'for TAG in ${IMAGE_TAG_LIST}' did and runs nothing, so it is not injectable. A scanner checking only for unquoted expansions may still flag that line. I have not run the action after these changes.

