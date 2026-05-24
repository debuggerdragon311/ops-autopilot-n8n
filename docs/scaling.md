# Scaling guide

inbox-pilot is designed to scale in three stages. You start at Stage 1 with zero config and upgrade by changing one or two lines — no workflow changes ever needed.

---

## Stage 1 — single node (default)

**Capacity:** ~500 emails/day  
**Cost:** $6–12/month (Hetzner CX22 or DigitalOcean Basic)  
**Config:** nothing to change, this is the default

```bash
docker compose up -d
```

n8n runs a single main process. All workflow executions are synchronous — one at a time. This handles most small teams comfortably.

**Recommended server:**
- Hetzner CX22: 2 vCPU, 4 GB RAM, €3.79/mo
- DigitalOcean Basic: 1 vCPU, 2 GB RAM, $6/mo
- Raspberry Pi 5 (4 GB): works well, just omit Ollama

---

## Stage 2 — queue mode with workers

**Capacity:** ~10,000 emails/day  
**Cost:** $20–40/month  
**Config:** 2 changes — one env var, one docker flag

### What changes

In queue mode, n8n splits into two roles:
- The **main process** handles the UI and webhook responses
- **Worker processes** pull jobs from Redis and execute them concurrently

Executions that previously blocked each other now run in parallel.

### How to enable

**Step 1:** Add to your `.env`:
```bash
EXECUTIONS_MODE=queue
WORKER_REPLICAS=4
```

**Step 2:** Restart with the queue profile:
```bash
docker compose --profile queue up -d
```

That's it. The `n8n-worker` service starts with 4 replicas. No workflow changes, no credential changes, no data migration.

### Verify it's working

```bash
docker compose ps
# Should show inbox-pilot-worker running (x4)

docker compose logs n8n-worker --tail=20
# Should show: "Worker is now ready"
```

### Tuning

Adjust concurrency per worker in `docker-compose.yml`:
```yaml
n8n-worker:
  command: worker --concurrency=10   # default 5
```

Increase `WORKER_REPLICAS` in `.env` for more parallelism. Each worker needs ~256 MB RAM.

---

## Stage 3 — Docker Swarm or Kubernetes

**Capacity:** unlimited (auto-scales on queue depth)  
**Cost:** $80+/month (multi-node cluster)  
**Config:** migrate compose file to Swarm stack or Helm chart

Most teams never need this. Consider it when Stage 2 is maxed out or you need zero-downtime deploys across multiple nodes.

### Docker Swarm

```bash
# Initialise Swarm (once)
docker swarm init

# Deploy the stack (uses same compose file)
docker stack deploy -c docker-compose.yml inbox-pilot

# Scale workers up/down live
docker service scale inbox-pilot_n8n-worker=8
```

Switch Postgres to a managed service (Supabase, RDS, Neon) before this stage — the named volume approach doesn't work well across multiple nodes.

### Kubernetes (Helm)

A Helm chart is on the roadmap. For now, translate the compose services 1:1 to Deployments + Services. Key notes:
- n8n main → `Deployment` with 1 replica + a `ClusterIP` service
- n8n-worker → `Deployment` with HPA targeting Redis queue depth metric
- Postgres → external managed DB or a StatefulSet with a PVC
- Redis → `Deployment` or managed Redis (Upstash, ElastiCache)
- Caddy → replace with an ingress controller (nginx, Traefik)

---

## Upgrade path summary

| From | To | Changes |
|---|---|---|
| Stage 1 | Stage 2 | Add `EXECUTIONS_MODE=queue` to `.env`, restart with `--profile queue` |
| Stage 2 | Stage 3 (Swarm) | `docker swarm init` + `docker stack deploy` |
| Stage 2 | Stage 3 (K8s) | Translate services to manifests, migrate Postgres to managed DB |

In all cases: **zero workflow changes**. The automation you build on day 1 runs identically at all scales.
