# Final Project – Group 8 (Observable Projects)

**Repo root:** `/workspaces/MAL_Final_Project`  
**Codespaces** with Docker + Cloudflared + SigNoz

## Public URLs (temporary via Cloudflare Quick Tunnels)
- Subscriber MFE (8082): https://charm-carefully-administration-chains.trycloudflare.com
- PayPal MFE (8084): https://playing-extra-gadgets-historic.trycloudflare.com
- WordPress (8086): https://generally-deutschland-revised-revisions.trycloudflare.com
- SigNoz UI (8080): 

> Note: trycloudflare.com URLs are ephemeral; re-run the tunnel commands if they change.

---

## Runbook (A → Z)

### 0) Prereqs (in Codespaces)
```bash
sudo /usr/local/share/docker-init.sh || true
docker info | sed -n '1,12p'

curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -o cloudflared
chmod +x cloudflared && sudo mv cloudflared /usr/local/bin/cloudflared
sudo apt-get update -y && sudo apt-get install -y jq tmux
```

### 1) Clone services
```bash
mkdir -p microfrontends && cd microfrontends
git clone https://github.com/rhildred/subscriber-micro-frontend.git
git clone https://github.com/rhildred/paypal-microfrontend.git
git clone https://github.com/rhildred/INFO8985-wordpress-otel.git
```

### 2) Start each service (ports: 8082, 8084, 8086)
```bash
cd subscriber-micro-frontend   && docker compose up -d && cd ..
cd paypal-microfrontend        && docker compose up -d && cd ..
cd INFO8985-wordpress-otel     && docker compose up -d && cd ..
```

### 3) Expose with Cloudflare Quick Tunnels
```bash
mkdir -p ~/tunnel-logs
cloudflared tunnel --no-autoupdate --url http://localhost:8082 --logfile ~/tunnel-logs/sub.log --loglevel info &
cloudflared tunnel --no-autoupdate --url http://localhost:8084 --logfile ~/tunnel-logs/pay.log --loglevel info &
cloudflared tunnel --no-autoupdate --url http://localhost:8086 --logfile ~/tunnel-logs/wp.log  --loglevel info &

# extract URLs
export SUB_URL=$(grep -ho "https://[a-zA-Z0-9.-]*trycloudflare.com" ~/tunnel-logs/sub.log | tail -n1)
export PAY_URL=$(grep -ho "https://[a-zA-Z0-9.-]*trycloudflare.com" ~/tunnel-logs/pay.log | tail -n1)
export WP_URL=$(grep -ho "https://[a-zA-Z0-9.-]*trycloudflare.com" ~/tunnel-logs/wp.log  | tail -n1)
```

### 4) Embed both MFEs into WordPress homepage
```bash
cd microfrontends/INFO8985-wordpress-otel
docker compose exec wordpress sh -lc '
set -e
cd /var/local/wordpress/wp-content/themes/twentytwentyfive
mkdir -p parts templates
cat > parts/mfes.html <<EOP
<!-- wp:group {"layout":{"type":"constrained"}} -->
<div class="wp-block-group">
<h2>Subscriber Microfrontend</h2>
<!-- wp:html --><iframe src="'"$SUB_URL"'" style="width:100%;height:420px;border:0;"></iframe><!-- /wp:html -->
<h2>PayPal Microfrontend</h2>
<!-- wp:html --><iframe src="'"$PAY_URL"'/docs" style="width:100%;height:420px;border:0;"></iframe><!-- /wp:html -->
</div>
<!-- /wp:group -->
EOP
grep -q "template-part.*mfes" templates/index.html || sed -i "1i <!-- wp:template-part {\"slug\":\"mfes\"} /-->" templates/index.html
'
```

### 5) SigNoz (observability)
```bash
cd /workspaces/MAL_Final_Project
git clone https://github.com/SigNoz/signoz.git
cd signoz/deploy/docker
docker compose -f docker-compose.yaml up -d

# expose UI
cloudflared tunnel --no-autoupdate --url http://localhost:8080 --logfile ~/tunnel-logs/sz.log --loglevel info &
export SIG_URL=$(grep -ho "https://[a-zA-Z0-9.-]*trycloudflare.com" ~/tunnel-logs/sz.log | tail -n1)
```

### 6) OTEL: WordPress → SigNoz (OTLP/HTTP)
```bash
cd /workspaces/MAL_Final_Project/microfrontends/INFO8985-wordpress-otel
cat > docker-compose.override.yml <<'YAML'
services:
  wordpress:
    environment:
      OTEL_SERVICE_NAME: wordpress
      OTEL_TRACES_EXPORTER: otlp
      OTEL_METRICS_EXPORTER: none
      OTEL_EXPORTER_OTLP_PROTOCOL: http/protobuf
      OTEL_EXPORTER_OTLP_ENDPOINT: http://host.docker.internal:4318
      OTEL_RESOURCE_ATTRIBUTES: deployment.environment=dev
      SUB_URL: "'"https://charm-carefully-administration-chains.trycloudflare.com"'"
    extra_hosts:
      - "host.docker.internal:host-gateway"
YAML
docker compose up -d
```

### 7) WordPress mu-plugin (server→server call to Subscriber)
```bash
docker compose exec wordpress sh -lc '
set -e
cd /var/local/wordpress/wp-content
mkdir -p mu-plugins
cat > mu-plugins/mfe-ping.php <<PHP
<?php
add_action("template_redirect", function () {
    $url = getenv("SUB_URL") ?: "http://localhost:8082/";
    $target = rtrim($url, "/") . "/";
    try { $resp = wp_remote_get($target, ["timeout"=>2,"headers"=>["User-Agent"=>"WP-MFE-Ping/1.0"]]); } catch (\Throwable $e) {}
});
PHP
'
```

### 8) OTEL: PayPal MFE (stub + middleware) → SigNoz
```bash
cd /workspaces/MAL_Final_Project/microfrontends/paypal-microfrontend
# requirements.txt has opentelemetry-api/sdk/exporter 1.28.0
# app_instrumented.py tries real app then falls back to stub; tracing_middleware.py adds spans
docker compose up -d --build
```

### 9) Generate traffic & verify in SigNoz
```bash
for i in {1..12}; do curl -s "https://playing-extra-gadgets-historic.trycloudflare.com/healthz" >/dev/null; done
for i in {1..12}; do curl -s "https://playing-extra-gadgets-historic.trycloudflare.com/docs"    >/dev/null; done
for i in {1..12}; do curl -s "https://generally-deutschland-revised-revisions.trycloudflare.com"          >/dev/null; done
echo "SigNoz: "
```

---

## What to demo
1. Open WordPress public URL → see both MFEs embedded.  
2. Open PayPal public URL → show  works (stub) and  (if real app loads).  
3. Open SigNoz → Services:  + .  
4. In **Traces**: 
   -  shows an **HTTP client** span calling the Subscriber URL each page load.  
   -  shows spans for  and .

