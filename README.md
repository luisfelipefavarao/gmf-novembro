# GMF — Comparativo Operacional Nov/2026 (Modelo × Mileide)

Site estático de 3 páginas comparando o primeiro mês da **Modelo** (projeto-piloto) com a **Mileide** (parceira já estabelecida) dentro da operação da GM Favarão, a partir dos dados de novembro/2026.

## Páginas

- `index.html` — Volume de resultados (itens vencidos, valor adjudicado, abertura por estado)
- `pagina-2.html` — Eficiência de preço (distância entre o valor adjudicado e o preço mínimo de cada disputa)
- `pagina-3.html` — Portfólio e oportunidades (desempenho da Modelo dentro do portfólio GM vs. em oportunidades novas)

## Deploy

Site 100% estático (HTML + CSS, sem build step). Para publicar na Vercel:

1. Importe este repositório em [vercel.com/new](https://vercel.com/new).
2. Framework preset: **Other** (ou "Static").
3. Build command / output directory: deixe em branco — a Vercel serve os arquivos da raiz diretamente.
4. Deploy.

## Estrutura

```
index.html
pagina-2.html
pagina-3.html
assets/
  style.css
  gmf-lockup.png   — identidade GMF (logo + nome), usada no topo de cada página
  gmf-mark.png     — monograma GMF isolado (usado como favicon)
```

## Dados de origem

Construído a partir da planilha `Apresentação GM e Modelo.xlsx` (3 tabelas: Itens vencidos, Diferença adjudicado vs. preço mínimo, Desempenho por tipo de item — novembro/2026).
