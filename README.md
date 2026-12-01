ï»¿# podcast-em-shorts

[![Sua live vira shorts](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O podcast-em-shorts êÂ© um kit gratuito, em Python, que transforma uma gravaêÂ§êÂ£o longa (podcast, live, entrevista ou aula) em vêÂ­deos curtos verticais. Ele lêÂª a transcriêÂ§êÂ£o, aponta os trechos que se entendem sozinhos, corta em 9:16 com o rosto ampliado e a tela embaixo, escreve a legenda palavra a palavra e confere cada quadro. Serve para quem grava muito e nêÂ£o tem tempo de editar. VocêÂª precisa de um computador com Python e ffmpeg; nenhuma conta, chave ou serviêÂ§o pago.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

## ComeêÂ§o rêÂ¡pido

```bash
git clone https://github.com/linnoff88-dev/podcast-em-shorts
cd podcast-em-shorts
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt faster-whisper
.venv/bin/python pes.py doutor
.venv/bin/python pes.py novo minha-live --video /caminho/da/live.mp4
.venv/bin/python pes.py tudo minha-live --modelo small --idioma pt
.venv/bin/python pes.py revisao minha-live      # aprove na pêÂ¡gina que abrir
.venv/bin/python pes.py exportar minha-live     # copia sêÂ³ os aprovados
```

## Comandos

`doutor`, `novo`, `transcrever`, `corrigir`, `palavras`, `candidatos`, `escolher`, `gancho`, `layout`, `render`, `checar-quadros`, `checar-conteudo`, `revisao`, `regra`, `exportar`, `tudo`. Cada um tem `--help`.

Para encontrar os êÂ­ndices usados na escolha manual:

```bash
.venv/bin/python pes.py palavras minha-live --de 540 --ate 600 --busca "liberdade"
.venv/bin/python pes.py escolher minha-live manual --ajustar s1=1239:1255
```

`palavras <ep> [--de <segundos>] [--ate <segundos>] [--busca <texto>]`
mostra frases inteiras que cruzam o intervalo (limites inclusivos). A busca
ignora maiêÂºsculas e acentos e combina com os filtros de tempo; todos sêÂ£o opcionais.
Cada linha traz o êÂ­ndice inicial, o tempo inicial e o êÂ­ndice final:
`[1239] 09:27.7  A IA constrêÂ³i um paraêÂ­so material.[1246]`.
Os êÂ­ndices comeêÂ§am em zero e os extremos de `--ajustar` sêÂ£o inclusivos.
`candidatos` tambêÂ©m mostra `ini` e `fim` na tabela legêÂ­vel.

`tudo` imprime o comando de revisêÂ£o usando o mesmo interpretador em execuêÂ§êÂ£o
(inclusive o da venv), com `pes.py` relativo quando executado na raiz do kit.
`revisao` imprime o endereêÂ§o e a dica para acesso pelo celular: rode com
`--host 0.0.0.0` e use o IP deste computador na mesma rede, mantendo a porta exibida.

- **Nada êÂ© publicado pelo kit.** Ele gera, checa e organiza; vocêÂª aprova.
- Marca (cores, fonte, legenda, duraêÂ§êÂ£o, quantidade) em `marca/marca.json`.
- Regras do kit em `regras/REGRAS.md`; as suas, a partir da R200, em `regras/MINHAS-REGRAS.md`.
- Skill para Claude Code / Codex em `skill/arckhe-podcast-em-shorts/`.
- Exemplos reais em `exemplos/` (3 shorts de uma live de 57 min).
- Testes: `python3 -m unittest discover -s tests -v`.

Detalhes têÂ©cnicos: [docs/SPEC.md](docs/SPEC.md) e [docs/IMPLEMENTACAO.md](docs/IMPLEMENTACAO.md).

Fonte Montserrat sob a SIL Open Font License (`marca/fontes/OFL.txt`). Detector de rosto YuNet (OpenCV Zoo), baixado na primeira execuêÂ§êÂ£o.

---

Feito pelo [ARCKHÉ AI](https://ARCKHÉ AI) ê¢â¬â IA na prêÂ¡tica, de graêÂ§a.

---

Projeto  - ARCKHÉe