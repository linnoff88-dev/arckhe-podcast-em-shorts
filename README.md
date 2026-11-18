# podcast-em-shorts

[![Sua live vira shorts](guia/assets/banner.jpg)](https://inematds.github.io/podcast-em-shorts/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O podcast-em-shorts Ã© um kit gratuito, em Python, que transforma uma gravaÃ§Ã£o longa (podcast, live, entrevista ou aula) em vÃ­deos curtos verticais. Ele lÃª a transcriÃ§Ã£o, aponta os trechos que se entendem sozinhos, corta em 9:16 com o rosto ampliado e a tela embaixo, escreve a legenda palavra a palavra e confere cada quadro. Serve para quem grava muito e nÃ£o tem tempo de editar. VocÃª precisa de um computador com Python e ffmpeg; nenhuma conta, chave ou serviÃ§o pago.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/podcast-em-shorts/guia/**

## ComeÃ§o rÃ¡pido

```bash
git clone https://github.com/inematds/podcast-em-shorts
cd podcast-em-shorts
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt faster-whisper
.venv/bin/python pes.py doutor
.venv/bin/python pes.py novo minha-live --video /caminho/da/live.mp4
.venv/bin/python pes.py tudo minha-live --modelo small --idioma pt
.venv/bin/python pes.py revisao minha-live      # aprove na pÃ¡gina que abrir
.venv/bin/python pes.py exportar minha-live     # copia sÃ³ os aprovados
```

## Comandos

`doutor`, `novo`, `transcrever`, `corrigir`, `palavras`, `candidatos`, `escolher`, `gancho`, `layout`, `render`, `checar-quadros`, `checar-conteudo`, `revisao`, `regra`, `exportar`, `tudo`. Cada um tem `--help`.

Para encontrar os Ã­ndices usados na escolha manual:

```bash
.venv/bin/python pes.py palavras minha-live --de 540 --ate 600 --busca "liberdade"
.venv/bin/python pes.py escolher minha-live manual --ajustar s1=1239:1255
```

`palavras <ep> [--de <segundos>] [--ate <segundos>] [--busca <texto>]`
mostra frases inteiras que cruzam o intervalo (limites inclusivos). A busca
ignora maiÃºsculas e acentos e combina com os filtros de tempo; todos sÃ£o opcionais.
Cada linha traz o Ã­ndice inicial, o tempo inicial e o Ã­ndice final:
`[1239] 09:27.7  A IA constrÃ³i um paraÃ­so material.[1246]`.
Os Ã­ndices comeÃ§am em zero e os extremos de `--ajustar` sÃ£o inclusivos.
`candidatos` tambÃ©m mostra `ini` e `fim` na tabela legÃ­vel.

`tudo` imprime o comando de revisÃ£o usando o mesmo interpretador em execuÃ§Ã£o
(inclusive o da venv), com `pes.py` relativo quando executado na raiz do kit.
`revisao` imprime o endereÃ§o e a dica para acesso pelo celular: rode com
`--host 0.0.0.0` e use o IP deste computador na mesma rede, mantendo a porta exibida.

- **Nada Ã© publicado pelo kit.** Ele gera, checa e organiza; vocÃª aprova.
- Marca (cores, fonte, legenda, duraÃ§Ã£o, quantidade) em `marca/marca.json`.
- Regras do kit em `regras/REGRAS.md`; as suas, a partir da R200, em `regras/MINHAS-REGRAS.md`.
- Skill para Claude Code / Codex em `skill/podcast-em-shorts/`.
- Exemplos reais em `exemplos/` (3 shorts de uma live de 57 min).
- Testes: `python3 -m unittest discover -s tests -v`.

Detalhes tÃ©cnicos: [docs/SPEC.md](docs/SPEC.md) e [docs/IMPLEMENTACAO.md](docs/IMPLEMENTACAO.md).

Fonte Montserrat sob a SIL Open Font License (`marca/fontes/OFL.txt`). Detector de rosto YuNet (OpenCV Zoo), baixado na primeira execuÃ§Ã£o.

---

Feito pelo [INEMA.CLUB](https://inema.club) â€” IA na prÃ¡tica, de graÃ§a.

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe