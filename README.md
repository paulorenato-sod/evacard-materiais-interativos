# Materiais Interativos Eva

Peças web interativas da Eva Benefícios para incorporar no site, no estilo da calculadora de assiduidade. Cada material é um arquivo HTML autossuficiente, com CSS e JavaScript embutidos, na identidade visual da Eva (Poppins, rosa e roxo, blocos alternados, CTA em pílula, mascote Ivo).

## Materiais disponíveis

| Material | Pasta | O que é |
|---|---|---|
| Termômetro de RH 2027 | `termometro-rh-2027/` | Diagnóstico de 8 perguntas que devolve um score de preparo do RH para 2027, com recomendações por produto e formulário de captura |

## Como incorporar no site

Existem três rotas. Escolha a que encaixa melhor na operação de vocês.

### Rota 1, widget de HTML no Elementor

1. Abra o arquivo `termometro-rh-2027/index.html` e copie todo o conteúdo.
2. No Elementor, arraste um widget de HTML para a página.
3. Cole o conteúdo e publique.

É a mesma mecânica da calculadora de assiduidade que já roda no site.

### Rota 2, arquivo no servidor com iframe

1. Suba a pasta `termometro-rh-2027/` para o servidor de vocês.
2. Aponte um iframe para o arquivo.

```html
<iframe
  src="/caminho/termometro-rh-2027/index.html"
  style="width:100%;max-width:760px;height:1100px;border:0;"
  title="Termômetro de RH 2027"
  loading="lazy">
</iframe>
```

### Rota 3, GitHub Pages

Serve o material direto do repositório, com uma URL pública para iframe.

1. No GitHub, vá em Settings, Pages.
2. Em Source, escolha a branch `main` e a pasta raiz.
3. Salve e aguarde alguns minutos.
4. A URL do material fica em `https://paulorenato-sod.github.io/evacard-materiais-interativos/termometro-rh-2027/`.

```html
<iframe
  src="https://paulorenato-sod.github.io/evacard-materiais-interativos/termometro-rh-2027/"
  style="width:100%;max-width:760px;height:1100px;border:0;"
  title="Termômetro de RH 2027"
  loading="lazy">
</iframe>
```

## Notas técnicas para o dev

- O envio do formulário está em modo protótipo, sem back-end. Conecte ao RD Station ou ao formulário embutido de vocês. Vale enviar o score, a faixa de preparo e as frentes em alerta como campos ocultos para enriquecer a qualificação do lead.
- As imagens do mascote Ivo estão embutidas no próprio arquivo, então a peça funciona sozinha, sem depender de nada externo.
- A altura do iframe pode precisar de ajuste conforme a largura da tela. Para altura automática, dá para usar um script de postMessage, se quiserem, é só pedir.
- Do lado de SEO, a página que hospedar o material deve ter title, meta description e H1 com termo de busca, além de um bloco de FAQ.

## Marca

Peças produzidas por Search One Digital para a Eva Benefícios. Fontes dos dados citados no Termômetro, IBGE, Ministério do Trabalho e Emprego, INSS, Gallup, Serasa Experian, Metadados e Pipo Saúde.
