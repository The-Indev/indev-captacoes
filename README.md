# Indev — Captações

Repositório de MVPs e landing pages para captação de clientes da Indev.

Cada cliente tem sua própria pasta, com landings hospedadas via **GitHub Pages**.

## Clientes ativos

| Cliente | Segmento | Link |
|---|---|---|
| Mariana Campos — Avantar | Corretora (Saúde, Seguros, Consórcio, Previdência) | [mariana-avantar/](https://the-indev.github.io/indev-captacoes/mariana-avantar/) |

## Estrutura

```
indev-captacoes/
├── README.md
└── <slug-do-cliente>/
    ├── index.html       # landing principal
    ├── <produto>.html   # landings adicionais
    └── assets/imagens
```

## Adicionar novo cliente

1. Criar pasta com slug URL-friendly (ex: `joao-silva-imoveis/`)
2. `index.html` é a entrada principal
3. Atualizar este README na tabela acima
4. `git add . && git commit && git push`
5. Pages atualiza automaticamente em ~1 min

---

© Indev · [infinitydev.tech](https://infinitydev.tech/)
