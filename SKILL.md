---
name: whatsapp-bubble-art
description: Gera uma arte PNG de balão de WhatsApp estilo dark mode a partir de qualquer citação ou depoimento. Use sempre que o usuário pedir para "criar arte do depoimento", "gerar balão de WhatsApp", "fazer print estilo WhatsApp", "criar imagem de depoimento", "montar arte de testemunho", ou quiser transformar uma frase/citação em visual de mensagem WhatsApp. Funciona com qualquer texto avulso — não precisa de arquivo de chat.
---

# WhatsApp Bubble Art — Gerador de Arte Dark Mode

Transforma qualquer citação ou depoimento em uma imagem PNG que imita o estilo visual do WhatsApp dark mode — pronta para usar em stories, posts, apresentações de vendas ou página de captura.

## O que você precisa coletar

Antes de gerar, confirme com o usuário:

1. **Texto** da mensagem (o depoimento/citação exata)
2. **Nome** do remetente — primeiro nome é suficiente. Se o usuário não quiser nome real, pode usar "Aluna" ou qualquer nome fictício.
3. **Horário** para exibir no canto — formato "HH:MM" ex: "14:21". Se o usuário não souber ou não quiser, use string vazia.

Se o usuário já forneceu tudo na mensagem inicial, vá direto para a geração sem perguntar.

## Nome do arquivo — palavra-chave do resultado

Antes de gerar, leia o texto do depoimento e escolha **uma ou duas palavras em português** que capturam o resultado principal. Essa palavra-chave vai compor o nome do arquivo, tornando fácil identificar o conteúdo só de olhar.

**Formato:** `bubble-[nome]-[palavra-chave].png`

A palavra-chave deve ser específica ao resultado, nunca genérica:
- ✅ `bubble-andreia-sem-doce.png` — sessão resolveu compulsão por doce
- ✅ `bubble-karina-quebrei-ciclos.png` — quebrou padrão geracional
- ✅ `bubble-francielle-ex-gratidao.png` — encerrou ciclo com ex
- ✅ `bubble-laura-me-respeito.png` — aprendeu a se posicionar
- ❌ `bubble-karina-depoimento.png` — genérico, não diz nada
- ❌ `bubble-andreia-resultado.png` — genérico, não diz nada

Use hífen para separar palavras compostas. Sem acentos, sem espaços.

## Gerar a arte

```bash
# Instalar Pillow se necessário (silencioso)
pip3 install Pillow -q 2>/dev/null || true

# Gerar o balão (substitua [nome] e [palavra-chave] pelos valores escolhidos)
python3 /Users/mac/.claude/skills/whatsapp-mentoria-garimpo/scripts/create_bubble.py \
  --name "[Primeiro nome]" \
  --text "[Texto do depoimento]" \
  --time "[HH:MM, ex: 14:21 — ou vazio]" \
  --output ~/Desktop/bubble-[nome]-[palavra-chave].png
```

**Formato do horário:** use "HH:MM" (ex: "14:21"), não data. Se vier de um chat WhatsApp parseado, use `msg["time"][:5]`.

**Importante ao passar o texto:** se o texto contém aspas simples, use aspas duplas para delimitar o argumento e vice-versa. Para textos muito longos com caracteres especiais, salve o texto em `/tmp/bubble_text.txt` e leia via `$(cat /tmp/bubble_text.txt)` ou passe via here-string.

## Após gerar

- Informe o caminho exato do arquivo com o nome gerado
- Diga ao usuário que pode abrir com `open ~/Desktop/bubble-[nome]-[palavra-chave].png` ou acessar diretamente no Desktop
- Pergunte se quer ajustes ou gerar mais versões

## Estilo visual gerado

- Fundo escuro WhatsApp (#111B21)
- Balão cinza escuro (#202C33) com cantos arredondados
- Nome do remetente em verde/teal (#00A884)
- Texto em branco
- Horário em cinza (#8696A0) no canto inferior direito
- Avatar circular com inicial do nome (sem foto)
- Tamanho do PNG se ajusta automaticamente ao tamanho do texto

## Múltiplas artes

Se o usuário quiser gerar várias artes de uma vez (ex: os Top 3 depoimentos do garimpo), gere todas em sequência e liste os caminhos ao final.
