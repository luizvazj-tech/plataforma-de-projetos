# Padrão Mallora de construção e passagem de ferramentas

Objetivo: qualquer sócio, com qualquer assistente de IA, consegue continuar uma ferramenta criada por outro, acrescentando sua especialidade sem refazer o que já existe.

## 1. Princípio central

A ferramenta não depende da conversa em que foi criada. O conhecimento fica em arquivos dentro do repositório:

| Arquivo | Conteúdo | Quem mantém |
|---|---|---|
| `ESPECIFICACAO.md` | Objetivo, público, base legal, regras de negócio com exemplos e resultados esperados | Sócio especialista da área |
| `AGENTS.md` | Instruções técnicas para a IA (lidas automaticamente por Codex, Copilot e outras; Claude via `CLAUDE.md`, Gemini via `GEMINI.md`) | Responsável pela ferramenta |
| `tests/` | Casos de conferência: entrada e resultado esperado, inclusive gabaritos oficiais | Quem altera a regra |
| `CHANGELOG.md` | Registro datado do que mudou, por quem e por quê | Quem altera |

Quem usa IA apenas no navegador (ChatGPT, Gemini, Claude.ai), sem acesso ao repositório, deve anexar à conversa o `AGENTS.md`, a `ESPECIFICACAO.md` e o arquivo que pretende alterar, e devolver o resultado pelo pull request.

## 2. Ciclo de vida de uma ferramenta

1. **Registro.** Antes de começar, inclua a ferramenta em `docs/CATALOGO.md` e verifique sobreposições. Nada começa fora do catálogo.
2. **Criação.** Crie o repositório copiando a pasta `modelo-ferramenta/` e preencha a `ESPECIFICACAO.md` antes do código.
3. **Contribuição.** O sócio que vai somar sua expertise cria um ramo (`contador/regra-fap`, `juridico/termos-uso`), faz a alteração com sua IA e abre um pull request.
4. **Revisão por área.** O responsável pela ferramenta aprova. Regra fiscal, contábil ou previdenciária exige revisão de um sócio contador; contrato, termos de uso e LGPD exigem revisão do sócio advogado.
5. **Publicação.** Somente o que está em `main` vai para o ambiente de produção (Etapa 3 do plano).

## 3. Tecnologia padrão

Para manter a passagem simples entre IAs diferentes, o padrão é:

- Ferramenta de tela: página HTML/CSS/JavaScript sem etapa de build, como já ocorre na maioria das ferramentas atuais.
- Serviço com login ou integrações: Node.js 20+, preferencialmente sem dependências externas.
- Exceções já existentes (Java na Calculadora RTC, AWS no Mesa Pronta) permanecem, documentadas no `AGENTS.md` da ferramenta.

## 4. Módulos comuns

Lógica repetida entre ferramentas vira módulo único, mantido em um só repositório e reutilizado pelas demais (exemplos: motor SERO, atualização pela Selic, regras do MEI). Copiar e colar código entre ferramentas é vedado, porque as cópias divergem.

## 5. Acesso dos sócios

Cada sócio usa sua própria conta no GitHub, adicionada como colaborador (Settings > Collaborators) ou, de preferência, como membro de uma organização Mallora no GitHub, para que os repositórios pertençam à sociedade e não a uma conta pessoal.
