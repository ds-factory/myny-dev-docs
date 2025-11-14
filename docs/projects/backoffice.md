# MyNy - BO (React + Vite)

Repositório: [github.com/ds-factory/myny-backoffice.git](https://github.com/ds-factory/myny-backoffice.git)

---

## Executar com Docker

```bash
git clone https://github.com/ds-factory/myny-backoffice.git
cd myny-backoffice

# Copiar variáveis de ambiente antes de subir o contêiner
cp .env.example .env

docker compose up -d    # compila a imagem e inicia o contêiner
```

A aplicação estará disponível em [http://localhost:5173](http://localhost:5173).

---

## Executar sem Docker

Para executar localmente, é necessário:

- Node na versão **20.11.1**
- Yarn instalado

### Passos:

```bash
git clone https://github.com/ds-factory/myny-backoffice.git
cd myny-backoffice

# Copiar variáveis de ambiente
cp .env.example .env


# Instalar dependências e iniciar o projeto
yarn install
yarn start
```

A aplicação estará disponível em [http://localhost:5173](http://localhost:5173).

---

## Workflows

Os workflows `Backoffice – Development/Staging/Production Deploy` publicam a pasta `dist/` via FTP após o build.
