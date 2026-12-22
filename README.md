# Agente de vagas

Um prompt em português que faz sua IA procurar vagas, se candidatar às que combinam com você e mandar um relatório no fim.

Funciona no Muse, no Claude e em outras IAs que consigam controlar um navegador.

## Qual arquivo usar

| Sua IA | Use |
|---|---|
| Muse | [`PROMPT.md`](PROMPT.md) |
| Claude | [`agente-de-vagas.zip`](agente-de-vagas.zip) |
| Claude Code ou outro agente que leia `SKILL.md` | pasta [`skills/agente-de-vagas`](skills/agente-de-vagas) |
| Qualquer outra | [`PROMPT.md`](PROMPT.md) |

## Tutorial: Muse

1. No computador, instale a extensão oficial **Muse from Meta** pela Chrome Web Store. Confira se o desenvolvedor é a Meta, porque existem extensões parecidas.
2. Entre na sua conta do Muse e abra o painel lateral. Ative a opção que permite usar este navegador ("Use this browser").
3. Nesse Chrome, deixe logados o e-mail, o LinkedIn e os sites de vagas que você usa.
4. Abra o [`PROMPT.md`](PROMPT.md), clique em **Copy raw file** e cole no chat do Muse.
5. Anexe seu currículo em PDF. A ficha no fim do prompt pode ir em branco: a IA pergunta o que faltar.
6. Escolha o navegador e o modo **Calibragem**. Você aprova as 5 primeiras vagas antes de ele seguir sozinho.

O app do Muse ainda não tem um botão oficial para instalar skills, por isso o caminho é colar o prompt.

## Tutorial: Claude

1. Baixe o [`agente-de-vagas.zip`](agente-de-vagas.zip).
2. No Claude, abra **Customize > Skills**, adicione o arquivo e ative a skill.
3. Conecte o Claude in Chrome para usar seu navegador já logado.
4. Anexe seu currículo e escreva: `rodar vagas`

### Instalar com um prompt

No Claude Code ou em outro agente que leia `SKILL.md` e tenha acesso ao terminal, cole:

```text
Olhe este repositório e instale a skill agente-de-vagas para mim: https://github.com/arthcc/agente-de-vagas
```

Depois, abra uma nova sessão, anexe seu currículo e escreva: `rodar vagas`

### Instalar pelo terminal

No Claude Code, copie a pasta para `~/.claude/skills/`:

```bash
git clone https://github.com/arthcc/agente-de-vagas.git
mkdir -p ~/.claude/skills
cp -r agente-de-vagas/skills/agente-de-vagas ~/.claude/skills/
```

## Seu Chrome ou o navegador da IA?

A IA pergunta isso no começo.

| | Seu Chrome | Navegador interno |
|---|---|---|
| Logins | Já estão abertos | Você entra em cada site |
| Acesso da IA | Tudo que estiver logado nele | Só o que você logar ali |
| Computador | Ligado, com o Chrome aberto | Depende da ferramenta |

Para limitar o acesso, crie um perfil do Chrome só para vagas.

## Comandos

`rodar vagas` · `pausar` · `status` · `pendências` · `mudar filtros`

## Antes de usar

- **Sites podem limitar sua conta.** O LinkedIn restringe automação. O prompt limita a rodada a 15 candidaturas, o que reduz o risco, mas não elimina.
- **A IA não mente por você.** Ela responde com base no seu currículo. Se faltar informação, a vaga fica pendente.
- **Testes e vídeos são com você.** Eles aparecem no relatório, com o prazo.
- **Nunca mande senha no chat.** Digite direto no site.
- **Não publique sua ficha preenchida.** Se fizer um fork, deixe seus dados fora dele.
- **Confira os envios.** IAs erram. Acompanhe as primeiras rodadas de perto.

Projeto independente, sem vínculo com Meta, Anthropic, LinkedIn ou as plataformas de vagas.

## Licença

[MIT](LICENSE). Pode usar, mudar e compartilhar.
