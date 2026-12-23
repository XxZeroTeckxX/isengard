# Isengard

[![Baixar](https://img.shields.io/badge/baixar-isengard--app.pages.dev-2ea44f)](https://isengard-app.pages.dev)
![Windows 10 ou 11](https://img.shields.io/badge/Windows-10%20ou%2011-0078D4)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Mais de 2.400 testes](https://img.shields.io/badge/testes-mais%20de%202.400-brightgreen)
[![Varredura de segredos](https://github.com/XxZeroTeckxX/isengard/actions/workflows/segredos.yml/badge.svg?branch=main)](https://github.com/XxZeroTeckxX/isengard/actions/workflows/segredos.yml)

Aplicativo gratuito para Windows que reúne investimentos do Brasil e dos Estados Unidos em um só
lugar, com atualização automática e a carteira guardada só no computador de quem usa.

**[Conhecer e baixar em isengard-app.pages.dev](https://isengard-app.pages.dev)**

![Painel do Isengard com uma carteira de exemplo](docs/telas/painel.png)

## O que ele faz

- **Carteira inteira em uma tela:** ações, FIIs, ETFs, BDRs, Tesouro Direto, renda fixa, caixinhas e
  ativos dos Estados Unidos, em reais e em dólares.
- **Atualização automática:** lê bancos e corretoras pelo Open Finance, importa os extratos da B3 e da
  Nomad e busca cotações, câmbio e CDI.
- **Proventos conferidos:** calcula quanto cada ativo deve pagar pela posição na data certa e compara
  com o que caiu na conta.
- **Impostos apurados:** DARF do mês com prazo, isenções, imposto do exterior e a simulação de vender
  hoje.
- **Rentabilidade de verdade:** separa o dinheiro aplicado do que a carteira rendeu, com TWR e XIRR.
- **Mais de 1.600 instituições brasileiras reconhecidas** pelo nome, CNPJ ou código do banco.

| Proventos                                                                     | Impostos                                         |
| ----------------------------------------------------------------------------- | ------------------------------------------------ |
| ![Proventos a receber e recebidos, com conferência](docs/telas/proventos.png) | ![Apuração de impostos](docs/telas/impostos.png) |

As telas são do programa real, com uma carteira fictícia: nomes, quantidades e valores são inventados.

## Como foi construído

```mermaid
flowchart LR
  F[Open Finance, B3, Nomad,<br/>câmbio e cotações] --> I[Importadores<br/>com leitura estrita]
  I --> D[(SQLite<br/>razão imutável)]
  D --> E[Motor financeiro<br/>e regras fiscais]
  E --> W[Interface React em<br/>janela nativa C++]
```

| Camada       | Tecnologia                                                            |
| ------------ | --------------------------------------------------------------------- |
| Linguagem    | TypeScript no Node.js 26, em um monorepo com pnpm                     |
| Interface    | React, Tailwind CSS e Recharts                                        |
| Dados        | SQLite, com migrações versionadas e histórico que não se altera       |
| Janela       | C++ com WebView2, em tela cheia e sem ponte com a página              |
| Distribuição | Executável único e instalador, sem exigir administrador               |
| Atualização  | Versões assinadas com Ed25519, verificadas antes de instalar          |
| Testes       | Mais de 2.400 testes automatizados, incluindo testes por propriedades |

## Decisões que sustentam o projeto

1. **Dinheiro nunca é ponto flutuante.** Todo valor usa decimal exato, e uma verificação automática
   impede números de ponto flutuante no cálculo financeiro.
2. **O histórico não se apaga.** Cada operação é um lançamento permanente. Corrigir é estornar e lançar
   de novo, então qualquer número da tela pode ser explicado passo a passo.
3. **O motor não conhece banco nem rede.** Posições, rentabilidade e proventos são funções puras, com
   cenários calculados à mão como referência dos testes.
4. **Imposto é dado, não código.** Cada regra fiscal tem fonte oficial e período de validade.
5. **Privacidade por arquitetura.** O servidor escuta só no próprio computador, a carteira não sai dele
   e as chaves de acesso ficam cifradas pelo Windows.

Mais detalhes em [docs/ARQUITETURA.md](docs/ARQUITETURA.md).

## Sobre este repositório

Aqui estão a apresentação e a arquitetura do projeto. O código-fonte do Isengard é fechado. Para
relatar uma falha de segurança em particular, veja [SECURITY.md](SECURITY.md).

Copyright © 2026 Luiz Henrique Egiert. Todos os direitos reservados: veja [LICENSE](LICENSE).
