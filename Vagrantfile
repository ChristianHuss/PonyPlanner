# frozen_string_literal: true

# Local VirtualBox prototype for the PonyPlanner IONOS VPS.
#
# Usage:
#   vagrant up --provider=virtualbox
#   vagrant ssh
#   ponyplanner-deploy
#
# Optional host environment variables:
#   PONYPLANNER_CPUS=2
#   PONYPLANNER_MEMORY=4096       # MiB
#   PONYPLANNER_HTTP_PORT=8080    # bound to 127.0.0.1 on the host
#   PONYPLANNER_HTTPS_PORT=8443   # bound to 127.0.0.1 on the host
#
# The project is mounted at /opt/ponyplanner. Runtime state and secrets stay
# inside the disposable VM under /srv/ponyplanner. PostgreSQL is deliberately
# not forwarded to the host. Disk encryption and off-server backups remain
# production topics; do not treat this local VM as a hardened production host.

http_port = Integer(ENV.fetch("PONYPLANNER_HTTP_PORT", "8080"))
https_port = Integer(ENV.fetch("PONYPLANNER_HTTPS_PORT", "8443"))
cpus = Integer(ENV.fetch("PONYPLANNER_CPUS", "2"))
memory = Integer(ENV.fetch("PONYPLANNER_MEMORY", "4096"))

provision_script = <<-'SHELL'
#!/usr/bin/env bash
set -euo pipefail

http_port="${1:-8080}"
https_port="${2:-8443}"
export DEBIAN_FRONTEND=noninteractive

echo "[ponyplanner] Installing system prerequisites..."
apt-get update
apt-get install -y ca-certificates curl gnupg openssl chrony ufw postgresql-client

echo "[ponyplanner] Installing Docker Engine and Compose..."
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
. /etc/os-release
ubuntu_codename="${UBUNTU_CODENAME:-${VERSION_CODENAME:-noble}}"
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu ${ubuntu_codename} stable" > /etc/apt/sources.list.d/docker.list
apt-get update
apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

cat > /etc/docker/daemon.json <<'EOF'
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
EOF
systemctl enable --now docker
systemctl restart docker

echo "[ponyplanner] Configuring time, directories, and secrets..."
systemctl enable --now chrony
timedatectl set-timezone Europe/Berlin
install -d -m 0755 -o vagrant -g vagrant /srv/ponyplanner
install -d -m 0755 -o vagrant -g vagrant /srv/ponyplanner/caddy /srv/ponyplanner/data
install -d -m 0700 -o vagrant -g vagrant /srv/ponyplanner/backups /srv/ponyplanner/secrets
secret_file="/srv/ponyplanner/secrets/deploy.env"
cat > /srv/ponyplanner/secrets/deploy.env.example <<'EOF'
# Local/VPS environment template. Keep real values out of Git and shell history.
POSTGRES_DB=ponyplanner
POSTGRES_USER=ponyplanner
POSTGRES_PASSWORD=replace-with-a-random-secret
DATABASE_URL=postgresql://ponyplanner:replace-with-a-random-secret@postgres:5432/ponyplanner?schema=public
SESSION_SECRET=replace-with-a-separate-random-secret
NODE_ENV=production
PORT=3000
TZ=Europe/Berlin
# Enable the full stack manually when the application code is available:
# COMPOSE_PROFILES=application
EOF
chown vagrant:vagrant /srv/ponyplanner/secrets/deploy.env.example
chmod 0600 /srv/ponyplanner/secrets/deploy.env.example

if [[ ! -f "${secret_file}" ]]; then
  echo "[ponyplanner] Generating local database and session secrets..."
  postgres_password="$(openssl rand -hex 32)"
  session_secret="$(openssl rand -hex 32)"
  (
    umask 077
    cat > "${secret_file}" <<EOF
POSTGRES_DB=ponyplanner
POSTGRES_USER=ponyplanner
POSTGRES_PASSWORD=${postgres_password}
DATABASE_URL=postgresql://ponyplanner:${postgres_password}@postgres:5432/ponyplanner?schema=public
SESSION_SECRET=${session_secret}
NODE_ENV=production
PORT=3000
TZ=Europe/Berlin
# COMPOSE_PROFILES=application
EOF
  )
  chown vagrant:vagrant "${secret_file}"
  chmod 0600 "${secret_file}"
fi

for required_variable in POSTGRES_DB POSTGRES_USER POSTGRES_PASSWORD DATABASE_URL SESSION_SECRET; do
  if ! grep -q "^${required_variable}=" "${secret_file}"; then
    echo "[ponyplanner] Missing ${required_variable} in ${secret_file}" >&2
    exit 1
  fi
done
if grep -q 'replace-with-' "${secret_file}"; then
  echo "[ponyplanner] Replace all template placeholders in ${secret_file}" >&2
  exit 1
fi

cat > /usr/local/bin/ponyplanner-deploy <<'DEPLOY'
#!/usr/bin/env bash
set -euo pipefail

if [[ "${EUID}" -ne 0 ]]; then
  exec sudo /usr/local/bin/ponyplanner-deploy "$@"
fi

project_root="/opt/ponyplanner"
secret_file="/srv/ponyplanner/secrets/deploy.env"
candidates=(
  "${project_root}/docker-compose.yml"
  "${project_root}/docker-compose.yaml"
  "${project_root}/compose.yml"
  "${project_root}/compose.yaml"
  "${project_root}/infrastructure/docker-compose.yml"
  "${project_root}/infrastructure/docker-compose.yaml"
  "${project_root}/infrastructure/compose.yml"
  "${project_root}/infrastructure/compose.yaml"
)

compose_file=""
for candidate in "${candidates[@]}"; do
  if [[ -f "${candidate}" ]]; then
    compose_file="${candidate}"
    break
  fi
done

if [[ -z "${compose_file}" ]]; then
  echo "No Compose file found under /opt/ponyplanner or /opt/ponyplanner/infrastructure." >&2
  echo "Add the PonyPlanner deployment files first, then rerun ponyplanner-deploy." >&2
  exit 1
fi

cd "$(dirname "${compose_file}")"
compose_cmd=(docker compose --project-name ponyplanner)
if [[ -f "${project_root}/package.json" && -f "${project_root}/infrastructure/Dockerfile" ]]; then
  compose_cmd+=(--profile application)
  echo "[ponyplanner] Application files detected; enabling the application profile."
fi
if [[ -f "${secret_file}" ]]; then
  compose_cmd+=(--env-file "${secret_file}")
  echo "[ponyplanner] Using environment file ${secret_file}"
fi

echo "[ponyplanner] Deploying ${compose_file}..."
"${compose_cmd[@]}" up -d --build
"${compose_cmd[@]}" ps
DEPLOY
chmod 0755 /usr/local/bin/ponyplanner-deploy

echo "[ponyplanner] Hardening SSH and configuring the firewall..."
install -d -m 0755 /etc/ssh/sshd_config.d
cat > /etc/ssh/sshd_config.d/60-ponyplanner.conf <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
EOF
sshd -t
systemctl reload ssh

ufw default deny incoming
ufw default allow outgoing
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw --force enable

cat > /etc/motd <<EOF
PonyPlanner VPS prototype
  Project:       /opt/ponyplanner
  Runtime state: /srv/ponyplanner
  Secrets:       /srv/ponyplanner/secrets/deploy.env
  Deploy:        ponyplanner-deploy
  Host HTTP:     http://127.0.0.1:${http_port} (after deployment)
  Host HTTPS:    https://localhost:${https_port} (after deployment)
  PostgreSQL is intentionally not forwarded to the host.
EOF

compose_found="$(find /opt/ponyplanner -maxdepth 2 -type f \( -name 'docker-compose.yml' -o -name 'docker-compose.yaml' -o -name 'compose.yml' -o -name 'compose.yaml' \) -print -quit)"
if [[ -n "${compose_found}" ]]; then
  echo "[ponyplanner] Compose file found; starting the deployment..."
  /usr/local/bin/ponyplanner-deploy
else
  echo "[ponyplanner] No Compose file yet. The VPS prototype is ready."
  echo "[ponyplanner] Add the deployment files, then run: ponyplanner-deploy"
fi

if [[ -f /var/run/reboot-required ]]; then
  echo "[ponyplanner] A reboot is recommended: vagrant reload"
fi
SHELL

Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.hostname = "ponyplanner-vps"
  config.vm.boot_timeout = 600
  config.ssh.insert_key = true

  # The host bindings keep the prototype local to this workstation.
  config.vm.network "forwarded_port", guest: 80, host: http_port,
                    host_ip: "127.0.0.1", auto_correct: false
  config.vm.network "forwarded_port", guest: 443, host: https_port,
                    host_ip: "127.0.0.1", auto_correct: false

  # Use the project as deployment source, but keep VM state out of the repo.
  config.vm.synced_folder ".", "/vagrant", disabled: true
  config.vm.synced_folder ".", "/opt/ponyplanner",
                          type: "virtualbox", owner: "vagrant", group: "vagrant"

  config.vm.provider "virtualbox" do |vb|
    vb.name = "ponyplanner-vps-prototype"
    vb.gui = false
    vb.cpus = cpus
    vb.memory = memory
    vb.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
  end

  config.vm.provision "shell",
                      inline: provision_script,
                      args: [http_port.to_s, https_port.to_s],
                      privileged: true

  config.vm.post_up_message = <<~MSG
    PonyPlanner VPS prototype is ready.

    PostgreSQL starts by default. When package.json and
    infrastructure/Dockerfile exist, the application profile also starts
    NestJS, the worker, and Caddy.

    Once the application profile is deployed:
      HTTP:  http://127.0.0.1:#{http_port}
      HTTPS: https://localhost:#{https_port}

    Inside the VM:
      vagrant ssh
      cd /opt/ponyplanner
      ponyplanner-deploy

    Optional secrets file:
      /srv/ponyplanner/secrets/deploy.env

    PostgreSQL is not forwarded. This is a disposable local prototype,
    not a hardened production VPS.
  MSG
end
