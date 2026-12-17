# Skills do e-book Segura o Dedo

Duas skills para o Claude que ajudam a criar e revisar vídeos curtos em português do Brasil, uma para Instagram e outra para TikTok. Elas acompanham o e-book **Segura o Dedo**, de João Lucas, mas funcionam sozinhas.

Uma skill é um conjunto de instruções que você instala no Claude para ele trabalhar de um jeito específico. Aqui o código é só texto: abra as pastas e leia o que cada uma manda o Claude fazer.

## Baixar

| Skill | Para que serve | Arquivo |
| --- | --- | --- |
| `roteiro-instagram` | Ideias, ganchos, roteiro, legenda e revisão para Reels | [roteiro-instagram.zip](roteiro-instagram.zip) |
| `roteiro-tiktok` | O mesmo, com as regras e o jeito do TikTok | [roteiro-tiktok.zip](roteiro-tiktok.zip) |

Para baixar, abra o arquivo e clique em "Download raw file".

## Instalar

Você precisa de uma conta no Claude (claude.ai). A assinatura não está incluída, e o uso gratuito tem limite de mensagens.

1. Em Settings > Capabilities, ative a opção de executar código e criar arquivos. Em telas mais novas, ela aparece como Create and edit files.
2. Na barra lateral, abra Customize > Skills, clique em + e escolha Create skill > Upload a skill. Envie cada `.zip` sem descompactar. Se a sua tela mostrar Plugins no lugar de Customize, use Add > Upload plugin. Os nomes dos menus mudam com o tempo, então veja a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
3. Abra uma conversa nova e escreva: "Use o roteiro-instagram e me ajude com um vídeo sobre [seu assunto]".

## Como usar

O Claude começa perguntando três coisas: o seu assunto e para quem você fala, se você aparece falando, mostra a tela ou só narra, e o que a pessoa deve fazer no fim do vídeo. Depois entrega uma peça completa:

- 3 ganchos de tipos diferentes, com o que ele escolheria;
- o roteiro com tempo, fala e texto na tela;
- o guia de edição e a legenda do post;
- o que testar no próximo vídeo.

Também dá para colar um roteiro seu e pedir a revisão, ou colar os números dos seus últimos 10 vídeos e pedir a leitura deles. Se você colar um texto ou um áudio transcrito seu, o Claude imita o seu jeito de falar.

## O que as skills não fazem

- Não prometem viralização, seguidores nem vendas.
- Não inventam número, resultado ou história. Quando falta dado, deixam `[seu dado]` e avisam.
- Não assistem ao vídeo. Para revisar, cole a transcrição e os números.
- Não publicam, não comentam e não mandam mensagem em seu nome.
- Em saúde, direito e dinheiro, não prometem resultado e lembram das regras do conselho profissional.

As regras das plataformas mudam. Confira no aplicativo antes de postar.

## Estrutura

```
roteiro-instagram/
  SKILL.md                instruções principais
  references/
    instagram.md          como o Instagram distribui vídeos, com as fontes
    roteiro.md            como escrever a peça
    revisao.md            revisão antes de entregar e leitura de métricas
roteiro-tiktok/
  SKILL.md
  references/
    tiktok.md
    roteiro.md
    revisao.md
```

## Aviso

Este material ajuda a criar e revisar vídeos. Ele não garante resultado e não é um produto da Anthropic.

## Licença

MIT. Você pode usar, copiar e adaptar. Veja o arquivo [LICENSE](LICENSE).
