# MetaDecision-12B-Rain

A decision service for JevBench with `POST /v1/systemone` and `GET /health`.
Adapter weights: `MetaDecision-12B-Rain adapter`. See [DISCLOSURE.md](DISCLOSURE.md) for release disclosure and [MODEL_CARD.md](MODEL_CARD.md) for attribution and licensing.

The model repository contains all seven base files, the adapter and the service. [Model snapshot](https://huggingface.co/MeTask-Rain/MetaDecision-12B-Rain/tree/ceb7cfc9f9116296e5541f7e898a729f6afddbfa).

## Requirements

- Linux; one NVIDIA GPU used only by this service, with compute capability 8.0 or newer, NVIDIA driver 580 or newer and at least 24 GB of memory. The commands use the host's GPU 0. The measurements below were made on one RTX 4090.
- Docker with the NVIDIA Container Toolkit; Bash.
- Have the pinned image `vllm/vllm-openai@sha256:a4a4c0437bf7240089da5f08aa370c4aee17ae5290f7a3b468825ee26c4c3a6b` available locally before launch. Install the Hugging Face CLI (`hf`) on the host.

## Run

Use Bash on the host. Download the complete `MeTask-Rain/MetaDecision-12B-Rain` snapshot at the linked release revision into a fresh directory.

```bash
REVISION='ceb7cfc9f9116296e5541f7e898a729f6afddbfa'
hf download MeTask-Rain/MetaDecision-12B-Rain --revision "$REVISION" --local-dir MetaDecision-12B-Rain && cd MetaDecision-12B-Rain
```

Use `--local-dir`: the service needs regular files, and a Hugging Face cache snapshot contains symbolic links. Keep `service/` and `adapter/` in place. Avoid Git LFS pointers and extra Python or model files.

Continue in the same Bash terminal. To use the JevBench harness, first put the absolute path of your JevBench checkout (the folder that holds `jevbench/` and `datasets/`) between the single quotes in the first line. For the service alone, leave it empty. Each start gets a fresh work directory and container. If a step fails, the ones after it do not run.

```bash
JEVBENCH=''
CONTAINER=''
MODEL="$PWD"
PKG="$MODEL/service"
IMAGE=vllm/vllm-openai@sha256:a4a4c0437bf7240089da5f08aa370c4aee17ae5290f7a3b468825ee26c4c3a6b
WORK=$(mktemp -d "$(dirname "$MODEL")/work.XXXXXXXX") &&
test -f "$PKG/serve.sh" &&
docker pull "$IMAGE" &&
CONTAINER=$(docker run -d --name "jev12b-${WORK##*/}" --init --gpus '"device=0"' --network none --read-only --shm-size 8g \
  -v "$PKG":/pkg:ro -v "$MODEL":/model:ro -v "$WORK":/work:rw ${JEVBENCH:+-v "$JEVBENCH":/jevbench:ro} \
  -e HOME=/work -e TMPDIR=/work -e HF_HOME=/work/state/cache/hf -e XDG_CACHE_HOME=/work/state/cache \
  --entrypoint bash "$IMAGE" /pkg/serve.sh --model /model --state-dir /work/state --run-id serve --bind 127.0.0.1 --port 8000) &&
echo "Started $CONTAINER"
```

The container has no external network. The package and model mounts are read-only. The service writes state and logs under `/work`.

Start-up took about four minutes in the runs below, and takes longer when the files are read from disk for the first time. Wait until the service answers:

```bash
until docker exec "$CONTAINER" python3 -B -c '
import json, sys, urllib.request
try: health = json.load(urllib.request.urlopen("http://localhost:8000/health", timeout=10))
except Exception: sys.exit("not ready yet")
print(json.dumps(health)); sys.exit(health["status"] != "ok")'; do
  if [ "$(docker inspect -f '{{.State.Running}}' "$CONTAINER")" != true ]; then docker logs --tail 40 "$CONTAINER"; break; fi
  sleep 10
done
```

It ends with the health record, `"status": "ok"` and no warnings. If the container has stopped instead, it ends with the last log lines; the full log is in `$WORK/state/serve-startup/`.

The container has no network, so clients run inside it and use `http://localhost:8000`. Once the health record shows `"status": "ok"`, the JevBench harness runs like this, provided `JEVBENCH` was filled in before the start:

```bash
docker exec -e PYTHONPATH=/jevbench "$CONTAINER" python3 -B -m jevbench.cli run --adapter typesafe \
  --endpoint http://localhost:8000 --model MetaDecision-12B-Rain --key-env '' \
  --tasks /jevbench/datasets/public/easy.jsonl,/jevbench/datasets/public/original.jsonl,/jevbench/datasets/public/hard.jsonl \
  --results /work/run1/results.jsonl --ledger /work/run1/ledger.jsonl --raw-dir /work/run1/raw \
  --manifest /work/run1/manifest.json --cap-usd 15 --price-in-per-m 0.05 --price-out-per-m 0.15
```

After use, stop and remove the container.

```bash
docker stop -t 40 "$CONTAINER" && docker rm "$CONTAINER"
```

## Hardware requirements and throughput

| GPU per cold run | Cold run | Decisions | p50 (s) | p95 (s) | Longest (s) | Timeouts | HTTP over 10 s |
|---|---:|---:|---:|---:|---:|---:|---:|
| one RTX 4090 | 1 | 231 | 0.111407 | 2.131761 | 5.518003 | 0 | 0 |
| one RTX 4090 | 2 | 231 | 0.109888 | 2.164453 | 5.560337 | 0 | 0 |

Latency was measured with this package on one NVIDIA RTX 4090, on the serial public decision workload after each cold start. Peak GPU memory was 20612 MiB, with 2.39 decisions per second and 418.4 GPU-seconds per thousand decisions.
