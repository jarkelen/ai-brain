# Global Preferences

- Use Docker Compose for all local development commands. Run them in the appropriate Compose service and avoid host runtimes such as `mise`.
- Load secrets through Doppler by starting each local development command with `doppler run --`.
- Example Rails console command: `doppler run -- docker compose run --rm app bin/rails c`.
