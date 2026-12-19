# Smart Home Watch — Dashboard

Front-end for the smart-home anomaly detection service: upload sensor data, train
the model, and read back where the LSTM autoencoder thinks something went wrong.

[![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)](src/)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)](tsconfig.json)
[![Vitest](https://img.shields.io/badge/tests-Vitest-6E9F18?logo=vitest&logoColor=white)](src/test/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Pages

| Page | What it does |
|---|---|
| `Dashboard` | Current health, `StatCard` tiles and `HealthBadge` |
| `DataPage` | Upload and inspect CSV sensor datasets |
| `TrainingPage` | Kick off training and follow progress |
| `AnalysisPage` | Reconstruction error over time, flagged anomalies (`Charts.tsx`) |

State comes from `hooks/useHealth.ts` over `services/api.ts`, typed in
`services/types.ts`.

## Run

```bash
npm ci
npm run dev
npm run test        # Vitest
```

Expects the backend from
[smart_hause](https://github.com/Baxrom0311/smart_hause) (FastAPI + TensorFlow).

## License

MIT — see [LICENSE](LICENSE).
