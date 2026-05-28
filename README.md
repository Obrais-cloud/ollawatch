# ollawatch

**Real-time terminal dashboard for multiple Ollama instances.**

Polls every host on a regular interval and prints a refreshing table — status (`UP`/`DOWN`), latency (ms), installed model count, currently loaded models, recent error if any. Colored, no curses, no deps.

```bash
./ollawatch --hosts http://127.0.0.1:11434,http://macstudio:11434
OLLAWATCH_HOSTS="http://127.0.0.1:11434,http://corsair:11434" ./ollawatch --interval 3
./ollawatch --once     # single snapshot (good for cron / scripts)
```

Probes `/api/tags` (installed) and `/api/ps` (loaded with keep-alive) in parallel per host with a 4s timeout. Each refresh clears the screen and re-renders.

Single file, Python stdlib only.

## License

MIT
