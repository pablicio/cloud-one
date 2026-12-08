# Cloud One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/cloud-one"><img src="../docs/covers/cloud-one-en.png" alt="Capa Cloud One" width="280"></a>
</p>


Cloud fundamentals with AWS, Google Cloud, Azure and DigitalOcean. Not a service catalog: the path from the image and the database to an account that bills at the end of the month.

<p align="center">
  [![Preview](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/cloud-one)
</p>

## Architecture

```mermaid
flowchart LR
  IMG[Imagem] --> NUVEM[Nuvem]
  DB[(Banco)] --> NUVEM
  NUVEM --> AWS[AWS]
  NUVEM --> GCP[GCP]
  NUVEM --> AZ[Azure]
  NUVEM --> DO[DigitalOcean]
```


## How to follow the book

This title teaches the tool in the environment itself — the shell, the pipeline, the cloud account. There is no single image that replaces that. Open `pt/capitulos/` at the chapter you are reading and run the example; the book shows the expected output.



Portuguese sources live in [`pt/`](../pt/). Chapter folders follow the book; `projeto-final/`, when present, is the system at the last chapter.

## How this book connects

- **[Docker One](../../docker-one/en/README.md)** — what you run in the cloud
- **[Linux One](../../linux-one/en/README.md)** — the VM is still Linux
- **[CI/CD One](../../cicd-one/en/README.md)** — who publishes to the account
- **[SQL One](../../sql-one/en/README.md)** — the managed database is still SQL

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
