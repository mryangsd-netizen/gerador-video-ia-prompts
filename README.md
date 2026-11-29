# Gerador Vídeo IA – Notas Técnicas de Prompt Engineering & Workflow

Gerador Vídeo IA (https://geradorvideoia.com/) é uma ferramenta brasileira de geração de vídeo e imagem via navegador, alimentada por três modelos de última geração: MiniMax H3, Google Veo 3.1 e Wan 2.7. Ideal para produtores que precisam de clipes brutos de 5 segundos, prontos para edição no Premiere Pro ou CapCut. Sem hype, sem promessas irreais: aqui estão os fatos.

## Parâmetros Técnicos

| Modelo | Resolução Máxima | Aspect Ratio | Créditos por execução (pré-visualização) |
|--------|------------------|--------------|------------------------------------------|
| MiniMax H3 | 720p (1280x720) | 16:9, 9:16 | 15 créditos |
| Google Veo 3.1 | 1080p (1920x1080) | 16:9, 9:16 | 30 créditos |
| Wan 2.7 | 720p (1280x720) | 16:9, 9:16 | 20 créditos |
| Imagem (todos modelos) | 1024x1024 | 1:1, 16:9, 9:16 | 5 créditos |

## Templates de Prompt (Copiar e Colar)

### Template 1: Clipe de Produto (16:9)
```
[Modelo: Google Veo 3.1] [Resolução: 1080p] [Aspect Ratio: 16:9]
Close-up de um copo de vidro com água gelada, gotas escorrendo pela superfície, iluminação suave de estúdio, fundo desfocado neutro. Movimento lento e constante. Duração: 5 segundos.
```

### Template 2: Cena Urbana (9:16)
```
[Modelo: MiniMax H3] [Resolução: 720p] [Aspect Ratio: 9:16]
Rua movimentada de São Paulo à noite, com letreiros de neon refletindo em poças d'água. Câmera estável, sem tremores. Pessoas caminhando em velocidade normal. Sem close extremo.
```

### Template 3: Natureza Abstrata (16:9)
```
[Modelo: Wan 2.7] [Resolução: 720p] [Aspect Ratio: 16:9]
Folhas verdes balançando ao vento suave, luz do sol filtrada por árvores, textura nítida. Movimento orgânico e natural. Sem objetos artificiais. Duração exata: 5 segundos.
```

## Dicas Práticas
- **Pré-visualize créditos** antes de gerar: o custo aparece no botão de execução.
- **Não use** negative prompts, seeds fixos ou "free forever" – não são suportados.
- **Teste em lote** com variações mínimas de prompt para comparar modelos.
