# Controle de visitantes para igrejas

**Português** | [English](README.en.md)

Sistema de cadastro e acompanhamento de visitantes feito com Google Planilhas, Google Forms e Google Apps Script. Ele mostra quem veio pela primeira vez, quem voltou e quem ainda precisa receber uma visita da equipe.

Projeto feito em dupla nas Atividades de Extensão II do curso de Análise e Desenvolvimento de Sistemas da UNIP (2º semestre de 2026), a partir do pedido de uma igreja da comunidade.

> **Privacidade:** todos os nomes, telefones e registros deste repositório são fictícios. A igreja atendida não é identificada.

![Painel com indicadores e gráficos](prints/painel.png)

## O problema

O pastor queria organizar o cadastro de membros e visitantes e conseguir responder perguntas simples:

- Quantos visitantes novos chegam por mês?
- Quem voltou e quem continua frequentando?
- Quem já recebeu uma visita de acompanhamento e quem ainda precisa?
- Quem decidiu aceitar Jesus ou foi batizado?

## Funcionalidades

- **Formulário de recepção:** o visitante informa seus dados e autoriza o uso deles.
- **Cadastro com ID:** cada pessoa tem um registro único na aba Pessoas.
- **Histórico de presenças:** uma linha por pessoa em cada culto ou evento.
- **Status automático:** 1ª vez, Retornou ou Frequente.
- **Alerta de visita:** destaca em vermelho quem precisa de acompanhamento.
- **Busca rápida:** por parte do nome ou pelo telefone.
- **Painel:** indicadores e gráficos que se atualizam sozinhos.

## Tecnologias

- Google Planilhas (a base foi feita em Excel)
- Google Forms
- Google Apps Script (JavaScript)
- Fórmulas: `CONT.SE`, `CONT.SES`, `MÁXIMOSES`, `ÍNDICE`, `CORRESP`, `SE`

## Como funciona por dentro

```mermaid
flowchart LR
    A[Google Forms] --> B[Apps Script]
    B --> C[Pessoas]
    B --> D[Presenças]
    D --> C
    E[Acompanhamento] --> C
    C --> F[Buscar]
    C --> G[Painel]
```

As abas se ligam pelo ID da pessoa. As fórmulas abaixo são as da linha 2 da aba Pessoas.

**Número de presenças:** conta quantas vezes o ID aparece na aba Presenças.

```
=SE($A2="";"";CONT.SE(Presenças!$C$2:$C$1000;$A2))
```

**Status:** depende do número de presenças.

```
=SE($A2="";"";SE($F2="Membro";"Membro";SE($N2=0;"Sem presença";SE($N2=1;"1ª vez";SE($N2<4;"Retornou";"Frequente")))))
```

| Presenças | Status |
|---|---|
| 0 | Sem presença |
| 1 | 1ª vez |
| 2 ou 3 | Retornou |
| 4 ou mais | Frequente |

Quem já é membro aparece sempre como "Membro".

**Alerta:** pede uma visita quando o visitante aceitou Jesus ou tem 2 presenças ou mais, e ainda não há nenhum registro na aba Acompanhamento.

```
=SE($A2="";"";SE($F2="Membro";"";SE($Q2>0;"Visitado";SE(OU($I2="Sim";$N2>=2);"PRECISA DE VISITA";"Aguardando"))))
```

### Automação do formulário

Na versão em uso, cada envio do formulário aciona um script que:

1. procura a pessoa pelo nome completo, ignorando acentos, maiúsculas e espaços extras;
2. reutiliza o ID de quem já tem cadastro ou cria um novo;
3. registra a presença com a data e o culto;
4. envia um e-mail à equipe quando alguém que já tinha vindo informa que não frequenta nenhuma igreja.

O script usa `LockService` para processar um envio por vez e reduzir o risco de IDs duplicados. O código ainda não está neste repositório.

## Como testar a planilha de exemplo

1. Baixe o arquivo [planilha-exemplo.xlsx](planilha-exemplo.xlsx).
2. Abra no Excel ou envie para o Google Drive e abra com o Google Planilhas.
3. Na aba **Buscar**, digite `Gabriela` ou `(00) 90000-0004` na célula amarela.
4. Na aba **Acompanhamento**, registre uma visita para o ID 3. Na aba Pessoas, o alerta muda de "PRECISA DE VISITA" para "Visitado".

A planilha de exemplo é a versão base, com as fórmulas e o painel. O formulário e o script não vêm junto com ela, então as presenças são digitadas à mão.

## Prints

As telas da planilha foram geradas a partir do arquivo de exemplo.

**Pessoas** (as colunas foram divididas em duas partes para facilitar a leitura)

![Aba Pessoas](prints/pessoas.png)

**Presenças**

![Aba Presenças](prints/presencas.png)

**Acompanhamento**

![Aba Acompanhamento](prints/acompanhamento.png)

**Buscar**

![Aba Buscar](prints/buscar.png)

**Formulário de recepção** (trecho)

![Formulário](prints/formulario.png)

## Autores

Projeto da faculdade desenvolvido em conjunto por:

- [matheusthsanches](https://github.com/matheusthsanches)
- [aquimpbgamer12345-cloud](https://github.com/aquimpbgamer12345-cloud)

## Minha participação

Organizei a planilha, estruturei o cadastro, configurei a busca por nome e telefone e escrevi as orientações de uso das abas. Meu colega de dupla, [aquimpbgamer12345-cloud](https://github.com/aquimpbgamer12345-cloud), configurou o formulário e cuidou da automação em Apps Script. O planejamento, os testes e a apresentação à igreja foram feitos em conjunto.

## O que aprendi

- **Escolher bem o que identifica cada registro.** Nos testes, usar o telefone juntava pessoas da mesma família em um só cadastro. Passamos a usar o nome completo.
- **Testar com dados que imitam o uso real.** Foi assim que vimos linhas antigas aumentando a contagem de presenças.
- **Cuidar dos dados pessoais desde o começo.** O formulário explica a finalidade dos dados e exige autorização.

## Próximos passos

- Publicar o código do Apps Script.
- Tratar nomes abreviados ou com erro de digitação, que hoje podem gerar um segundo cadastro.
