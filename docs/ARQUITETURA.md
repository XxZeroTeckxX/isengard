# Arquitetura

O Isengard é um programa local: o servidor, o banco e a interface rodam no computador de quem usa. A
interface só mostra dados e envia pedidos. Toda regra financeira fica no motor, separada da tela, do
banco e da rede.

## Pacotes

| Pacote        | Responsabilidade                                                                    |
| ------------- | ----------------------------------------------------------------------------------- |
| `domain`      | Decimal exato, dinheiro, quantidades e formatação em português                      |
| `db`          | SQLite, migrações, razão imutável, backup e restauração                             |
| `engine`      | Posições, avaliação diária, rentabilidade, proventos e renda fixa, em funções puras |
| `fiscal`      | Regras fiscais como dados e apurações mensal e anual                                |
| `importers`   | Leitura estrita dos extratos da B3, da Nomad e de outros arquivos                   |
| `market-data` | Câmbio, CDI, cotações e calendários de dias úteis                                   |
| `app`         | Casos de uso: lançamentos, importações, Open Finance, painel e impostos             |

As aplicações usam esses pacotes: o servidor local com a linha de comando, a interface em React e a
janela nativa em C++.

## O caminho de um número

1. A informação chega pelo Open Finance, por um extrato ou por um lançamento manual.
2. O importador lê o arquivo de forma estrita. Um campo desconhecido é recusado, nunca adivinhado.
3. O caso de uso roda o motor com a mudança antes de gravar. Uma venda maior que a posição, por exemplo,
   é recusada com a explicação.
4. O lançamento entra no razão, que só aceita inclusões. Gatilhos do banco impedem alterar ou apagar.
5. O motor recalcula posições, câmbio e rentabilidade a partir do razão.
6. A tela mostra o valor, e o botão de explicar percorre os passos até a origem.

A mesma operação vinda de duas fontes é reconhecida e não entra duas vezes.

## Precisão

- Todo cálculo financeiro usa decimal exato. A verificação do projeto falha se encontrar ponto
  flutuante nessa parte do código.
- O resultado de cada dia é separado em efeito do preço, efeito do câmbio e dinheiro aplicado, e a soma
  fecha sem resíduo.
- Cenários calculados à mão servem de referência, e testes por propriedades exploram combinações que
  ninguém escreveria.

## Segurança e privacidade

- O servidor escuta só em `127.0.0.1`, exige um token aleatório em cada pedido e confere a origem.
- A janela carrega apenas a tela do próprio programa e não abre endereços de fora.
- As chaves das fontes e do Open Finance são cifradas pelo Windows e nunca voltam para a tela.
- Segredos são mascarados em registros e mensagens.
- A atualização só instala versões com a assinatura Ed25519 correta e volta para a anterior se a nova
  não abrir.

## Continuidade

- Cada mudança na carteira gera um backup verificado, e a restauração pode ser desfeita.
- Antes de cada migração do banco, o programa guarda uma cópia.
- A atualização diária roda mesmo com o programa fechado, por uma tarefa do Windows.
