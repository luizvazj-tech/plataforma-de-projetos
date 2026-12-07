# Instruções para qualquer assistente de IA (Claude, ChatGPT/Codex, Gemini, Copilot ou outro)

Este arquivo orienta qualquer assistente de IA que trabalhe nesta ferramenta. Complete a seção "Particularidades" abaixo.

## Antes de alterar qualquer coisa

1. Leia `ESPECIFICACAO.md` da ferramenta. Ela é a fonte da verdade das regras de negócio; o código apenas a executa.
2. Confira em o catálogo do repositório central (luizvazj-tech/plataforma-de-projetos, docs/CATALOGO.md) se já existe ferramenta que faça o mesmo. Se existir, reutilize-a ou proponha a fusão, em vez de criar outra.
3. Leia o `CHANGELOG.md` para saber o que mudou por último e por quem.

## Regras obrigatórias

- Toda regra tributária, trabalhista, previdenciária ou jurídica deve citar a base legal exata (lei, artigo, parágrafo, inciso) e a fonte oficial na `ESPECIFICACAO.md`. Na dúvida, marque `[VERIFICAR FONTE OFICIAL]`; nunca invente artigo, ato normativo ou precedente.
- Alterou uma regra? Atualize, no mesmo envio, a `ESPECIFICACAO.md`, o teste correspondente em `tests/` e o `CHANGELOG.md`.
- Nunca grave no repositório dados de clientes, planilhas reais, XML de terceiros, senhas, tokens ou arquivos `.env`. Use dados fictícios nos testes.
- Trabalhe em um ramo (branch) próprio e entregue por pull request. Não envie direto para `main`.
- Textos de tela, comentários e documentação em português do Brasil.
- Prefira a tecnologia padrão de docs/PADRAO.md do repositório central. Nova dependência ou nova linguagem só com justificativa no pull request.

## Ao terminar

Descreva no pull request, em linguagem simples, o que mudou, qual regra foi afetada, como foi testado e o que o próximo sócio precisa revisar.

## Particularidades desta ferramenta

- Tecnologia: ____
- Como executar localmente: ____
- Como rodar os testes: ____
