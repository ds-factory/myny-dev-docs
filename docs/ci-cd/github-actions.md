# Workflows GitHub

| Projeto | Arquivo CI | Gatilho | Destino |
|---------|-----------|---------|---------|
| API | `develop.yml` | push `develop` | Staging |
| API | `staging.yml` | push `main` | Staging |
| API | `production.yml` | release published | Produção |
| BO  | `develop.yml` | push `develop` | Staging |
| BO  | `staging.yml` | push `main` | Staging |
| BO  | `production.yml` | release published | Produção |
| Web | `develop.yml` | push `develop` | Staging |
| Web | `staging.yml` | push `main` | Staging |
| Web | `production.yml` | release published | Produção |
| DS  | `develop.yml` | push `develop` | Staging |
| DS  | `staging.yml` | push `main` | Staging |
| DS  | `production.yml` | release published | Produção |
