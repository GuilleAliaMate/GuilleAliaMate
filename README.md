<!-- ══════════════════════════════════════════════════════════════════════════ -->
<!--  Theme: Signal Black  •  Accent: #ffb000  •  Author: Guillermo Aliaga      -->
<!-- ══════════════════════════════════════════════════════════════════════════ -->

<div align="center">

<img src="banner.svg" width="100%" alt="Guillermo Aliaga, Fullstack Developer"/>

**`TypeScript`** · **`Python`** · **`AWS`** · **`IoT`** · **`Claude Code`** · **`Terraform`** · **`Docker`** · **`WebGL`**

<sub>Full Stack & IoT Developer · Exceeding the limits</sub>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=14&duration=3000&pause=1000&color=ffffff&center=true&vCenter=true&repeat=true&width=560&lines=%24+ansible-playbook+site.yml;%24+terraform+plan+-out%3Dtfplan;%24+docker+compose+up+-d;%24+npm+run+build+%26%26+git+push" alt="Typing SVG" />
</a>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/typescript/ffffff"><img src="https://cdn.simpleicons.org/typescript/000000" width="36" height="36" alt="TypeScript"/></picture>
&nbsp;&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/python/ffffff"><img src="https://cdn.simpleicons.org/python/000000" width="36" height="36" alt="Python"/></picture>
&nbsp;&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/nextdotjs/ffffff"><img src="https://cdn.simpleicons.org/nextdotjs/000000" width="36" height="36" alt="Next.js"/></picture>
&nbsp;&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/react/ffffff"><img src="https://cdn.simpleicons.org/react/000000" width="36" height="36" alt="React"/></picture>
&nbsp;&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/threedotjs/ffffff"><img src="https://cdn.simpleicons.org/threedotjs/000000" width="36" height="36" alt="Three.js"/></picture>
&nbsp;&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/aws-white.svg"><img src="./assets/aws-black.svg" width="36" height="36" alt="AWS"/></picture>
&nbsp;&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/terraform/ffffff"><img src="https://cdn.simpleicons.org/terraform/000000" width="36" height="36" alt="Terraform"/></picture>
&nbsp;&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/ansible/ffffff"><img src="https://cdn.simpleicons.org/ansible/000000" width="36" height="36" alt="Ansible"/></picture>
&nbsp;&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/docker/ffffff"><img src="https://cdn.simpleicons.org/docker/000000" width="36" height="36" alt="Docker"/></picture>
&nbsp;&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/postgresql/ffffff"><img src="https://cdn.simpleicons.org/postgresql/000000" width="36" height="36" alt="PostgreSQL"/></picture>
&nbsp;&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/supabase/ffffff"><img src="https://cdn.simpleicons.org/supabase/000000" width="36" height="36" alt="Supabase"/></picture>
&nbsp;&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/githubactions/ffffff"><img src="https://cdn.simpleicons.org/githubactions/000000" width="36" height="36" alt="GitHub Actions"/></picture>

</div>

<img src="assets/page-separator.svg" width="100%" alt=""/>

### `$ whoami`

Most developers stop at the API. I like following the signal all the way down: from a satellite fix on a moving taxi to the ad on its screen.

I work as a Full Stack & IoT developer at a taxi-screen advertising startup, where live GPS positions decide which ad each screen shows. On my own I build the tools around that world: fleet consoles, real-time maps, and a few things that are just fun to look at. I'm preparing the **AWS Certified Cloud Practitioner**.

```yaml
Role:      full stack + iot         # web on top, devices underneath
Signal:    gps → cloud → screen     # the whole chain, not one layer
Infra:     as code                  # nothing clicked together in a console
Origin:    enterprise N2 support    # that's why I debug fast
```

<img src="assets/page-separator.svg" width="100%" alt=""/>

### `$ ps aux | grep lab`

```console
NAME              STATUS    WHAT
heavy-iot         running   fleet console: Ansible runs from the browser, live output, 3D viewer
birds-eye         running   real-time GIS on MapLibre, Supabase Realtime and PostGIS
countdown-player  running   a countdown page that survives a wrong clock and a dropped connection
portfolio-v2      running   a WebGL black hole drawn as a 1-bit halftone picture
slide-presenter   running   keyboard-driven slides on Remotion, with synthesized sound effects
```

| Project | Why it's interesting |
| --- | --- |
| **`heavy-iot`** | One console to provision and monitor an IoT fleet. Ansible playbooks run from the browser and stream live output over Socket.IO. PostgreSQL 16 and LocalStack DynamoDB in Docker Compose, the DynamoDB table in Terraform, CI/CD on GitHub Actions, a Three.js (React Three Fiber) device viewer, and 14 written architecture decisions. |
| **`birds-eye`** | Devices share their GPS every 3 seconds through Supabase Realtime. The cell-tower map uses PostGIS with bounded spatial queries, native MapLibre clusters and stale-response protection, with SQL migrations covered by transactional database tests. A streaming importer loads public cell data without loading it all into memory. |
| **`countdown-player`** | A static page for kiosk screens. It asks a time API for the real time, corrects for the round trip, then counts with the browser's steady timer, so it keeps going if the connection drops. If the clock is clearly wrong and no sync has worked yet, it shows `--` instead of a wrong number. |
| **`portfolio-v2`** | A custom GLSL gravitational-lensing shader, a Blender disk of orbs generated with Python scripts, and a 1-bit halftone renderer. Next.js 16 and React 19, with no runtime dependencies beyond them. |
| **`slide-presenter`** | A slide engine built on Remotion's `<Player>`: one file per slide, playback that pauses at steps, and sound effects synthesized in code. I use it for my AWS and load-balancing courses. |

<img src="assets/page-separator.svg" width="100%" alt=""/>

### `$ cat stack.yml`

```yaml
web:      [typescript, next.js, react, tailwind, three.js, webgl, glsl]
backend:  [node, express, socket.io, python]
data:     [postgresql, postgis, supabase, dynamodb, influxdb]
infra:    [aws, terraform, ansible, docker, github-actions, localstack]
tooling:  [blender, remotion, maplibre]
```

<img src="assets/page-separator.svg" width="100%" alt=""/>

### `$ cat now.txt`

- Studying for the **AWS Certified Cloud Practitioner**
- Pushing the 3D side further: shaders, Three.js and generated models
- Turning my lab projects into things I can write about

<img src="assets/page-separator.svg" width="100%" alt=""/>

```console
$ echo $STATUS
open to full stack, cloud and forward deployed engineer roles
```
