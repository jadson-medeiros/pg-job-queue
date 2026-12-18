# pg-job-queue

A durable job queue for Node.js that uses PostgreSQL as its only dependency.

Workers claim jobs with `SELECT ... FOR UPDATE SKIP LOCKED`, so several workers can run against the same table without double processing.

## Status

Early stage. The features below are the target, not what exists today.

## Planned features

- Enqueue and dequeue with configurable worker concurrency
- Retries with exponential backoff and a dead-letter state
- Scheduled jobs (`runAt`)
- Idempotency keys to avoid duplicate enqueues
- Visibility timeout so jobs from a crashed worker go back to the queue
- A small CLI to inspect queue status
- Later: multi-step workflows with persisted state and resume after a crash

## Running locally

```bash
docker compose up -d
export DATABASE_URL=postgres://postgres:postgres@localhost:5432/pg_job_queue
npm install
npm test
```

## License

MIT
