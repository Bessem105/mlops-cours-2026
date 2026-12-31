# Benchmark de latence — german-credit, modèle v11

1000 appels par backend, après 10 appels de chauffe · x86_64 · Python 3.12.3

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 10.155 | 22.250 | 32.978 |
| onnx_python | 0.158 | 0.371 | 1.628 |
| onnx_batch_100 | 0.752 | 3.379 | 10.016 |

Accélération ONNX vs scikit-learn (P50, 1 ligne) : x64.3
