# Cloud One

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/cloud-one"><img src="docs/covers/cloud-one.png" alt="Capa Cloud One" width="280"></a>
</p>


Fundamentos de nuvem com AWS, Google Cloud, Azure e DigitalOcean. Não é um catálogo de serviços: é o caminho da imagem e do banco até uma conta que cobra no fim do mês.

<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/cloud-one)
</p>

## Arquitetura

```mermaid
flowchart LR
  IMG[Imagem] --> NUVEM[Nuvem]
  DB[(Banco)] --> NUVEM
  NUVEM --> AWS[AWS]
  NUVEM --> GCP[GCP]
  NUVEM --> AZ[Azure]
  NUVEM --> DO[DigitalOcean]
```


## Como acompanhar o livro

Este título ensina a ferramenta no próprio ambiente — o terminal, o pipeline, a conta na nuvem. Não há uma imagem única que substitua isso. Abra `pt/capitulos/` no capítulo que está lendo e rode o exemplo; o livro mostra a saída esperada.



O código em português está em [`pt/`](pt/). `capitulos/` acompanha o livro; `projeto-final/`, quando existe, é o sistema no último capítulo.

## Com quem este livro conversa

- **[Docker One](../docker-one/)** — o que você sobe na nuvem
- **[Linux One](../linux-one/)** — a VM continua sendo Linux
- **[CI/CD One](../cicd-one/)** — quem publica na conta
- **[SQL One](../sql-one/)** — o banco gerenciado ainda é SQL

## Licença

O código é MIT (Thiago Nogueira / Editora Pensar Bem). O texto, as capas e as artes dos livros são da editora.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [catálogo de tecnologia](https://www.pensarbem.com.br/tecnologia)
