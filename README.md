# Counters

## Imagen

`.github/workflows/image.yml` valida y compila cada PR. En `main` publica el paquete privado `ghcr.io/pablodz/counters` con el `GITHUB_TOKEN` de Actions, con una etiqueta por ejecución y `latest`, y conserva las diez versiones más recientes. El Deployment `default/counters` de k3s descarga la imagen con el Secret `default/ghcr-pull` (token clásico de `pablodz` con solo `read:packages`). El rollout es manual:

```sh
kubectl -n default set image deployment/counters counters=ghcr.io/pablodz/counters:<etiqueta>
kubectl -n default rollout status deployment/counters
```
