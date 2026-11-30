# Weather Service

Home-lab .NET 10 microservice: give it a city name, get the current weather back as JSON.
Built to practice the full path from code → container → Kubernetes (kind) → Argo CD.

## Status
- **Version:** 1.0.0 (in progress)
- **Done:** project created (controllers), `/health` endpoint, `WeatherResponse` record
- **Next:** `CurrentWeather` record, `IWeatherProvider` interface, fake provider, `WeatherController`

## Endpoints
| Method | Path | Returns |
|---|---|---|
| GET | `/health` | `Healthy` (used by Kubernetes probes) |
| GET | `/weather?city={name}` | Current weather as JSON (planned) |

## Settings
- `Weather:TemperatureUnit`: `celsius` or `fahrenheit`, differs per environment (ConfigMap)
- `App:Version`: returned in every response, built into the image

## Run locally (WSL Ubuntu)
```
cd ~/projects/WeatherService
dotnet watch
curl -w '\n' http://localhost:5115/health
```

## Data source
Weather data by [Open-Meteo.com](https://open-meteo.com/) (free, no API key, CC BY 4.0).
1.0.0 uses a fake provider; 1.0.1 adds the real Open-Meteo calls.

## Roadmap
- [ ] 1. Write and run locally (in progress)
- [ ] 2. Multi-stage Dockerfile, image tagged 1.0.0 (never `latest`)
- [ ] 3. Load the image into kind cluster `dev`
- [ ] 4. Deploy repo: base + overlays (development, product-test, staging), probes on `/health`, CPU/memory, ConfigMap
- [ ] 5. Argo CD Application per environment, auto-sync on
- [ ] 6. Release 1.0.1: real Open-Meteo provider → new tag → bump `newTag` → Argo CD deploys
- [ ] 7. GitHub Actions builds and pushes the image to ghcr.io

## Repos
- Code: [abrand55/weather-service](https://github.com/abrand55/weather-service)
- Deploy: (created in step 4)
- Kubernetes lab: [abrand55/k8s-learning](https://github.com/abrand55/k8s-learning)