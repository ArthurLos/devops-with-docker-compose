# 2.11 Your dev env

For a personal full-stack CV project (React/Vite frontend, FastAPI backend, MySQL database)
I already use Docker Compose for the whole development environment:

- Both `frontend` and `backend` are built from their own Dockerfiles and bind-mount the
  source code (`./frontend:/app`, `./backend:/app`) so code changes on the host are picked
  up live, without rebuilding the image.
- The frontend container runs `pnpm run dev` (Vite's dev server with HMR). An anonymous
  volume on `/app/node_modules` keeps the container's own installed dependencies from
  being overwritten by the bind mount.
- `CHOKIDAR_USEPOLLING=true` and `WATCHPACK_POLLING=true` are set so file-change detection
  keeps working reliably under Docker Desktop with WSL2, which otherwise can miss changes
  made through a Windows-side bind mount.
- The backend container runs `uvicorn --reload`, so editing a Python file restarts the API
  automatically, same idea as `nodemon` in the course example.
- `pnpm`/Poetry's package caches are mounted as build cache (`--mount=type=cache`), so
  `docker compose build` after a dependency change is fast.
- A MySQL database is included as its own service with a named volume
  (`db_mysql_data:/var/lib/mysql`) for persistence, so the whole stack -- frontend,
  backend and database -- runs with just `docker compose up`, no local Node, Python,
  pnpm, Poetry or MySQL installation needed.
