# radarr4k-extended-swarm

Second 4K (2160p) Radarr instance, dedicated to extended / director's cut /
unrated editions. It is a peer of `radarr4k-swarm`, not a replacement for it.

| | |
|---|---|
| Purpose | Holds the 4K extended cut of a movie; `radarr4k-swarm` holds the 4K theatrical |
| Root folder | `/movies/4K-Extended` -> host `/media/Multimedia/Movies/4K-Extended` |
| Host port | 7881 (host mode, pinned to ore-dock-110-6) |
| Live service | `svc:radarr4k-extended-swarm_radarr4k-extended` |
| Git repo | https://github.com/chaseoriginal/radarr4k-extended-swarm |
| Compose file | `docker-compose.yml` |
| Auto-update poll | every 900s |

## Why a second instance

Radarr stores exactly one file per movie. A second grab of the same title in
the same instance either is rejected ("not an upgrade") or replaces the first
file. Edition variants therefore need one instance per version slot.

## Plex

Plex library section 1 ("Movies") holds several locations
(`/media/Movies/Standard`, `/media/Movies/4K`, ...) and merges the same
title from different locations into one movie with multiple versions. Adding
`/media/Movies/4K-Extended` as another location of that section makes the 4K
extended cut show up as an extra version of the same movie.

## Edition steering

Same custom formats as the standard peers: `Edition - Extended`,
`Edition - Director's Cut`, `Edition - Unrated`, `Edition - Special Edition`,
`Edition - Ultimate`, `Edition - Criterion` score +10000 and the profile's
minimum custom format score is 9000, so only edition-marked releases are
eligible.

## Files

- `docker-compose.yml` - derived from the live service spec of the sibling
  `radarr4k-swarm` stack, with a different config volume and host port.
  Named volumes are declared with an explicit `name:` on purpose.
- `.env.example` - no variables required today.

## How a change is deployed

1. Edit `docker-compose.yml` and push to `main`.
2. Portainer polls the repo and redeploys automatically (15m).

## Verifying a deployment

```bash
docker service ls --filter name=svc:radarr4k-extended-swarm
docker service inspect svc:radarr4k-extended-swarm_radarr4k-extended \
  --format '{{json .Spec.TaskTemplate.ContainerSpec.Mounts}}'
```
