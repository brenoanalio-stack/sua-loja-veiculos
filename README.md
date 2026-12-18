# Sua Loja Veículos: site de amostra (coringa)

Site de exemplo para mostrar às lojas de veículos. O design é idêntico ao site padrão (Santa Clara Veículos), com as cores azuis dele, mas a loja, o endereço, o telefone, o CNPJ e o estoque são fictícios. Todas as fotos são livres, do Wikimedia Commons, e os créditos estão no rodapé ("Créditos das fotos").

## O que tem na pasta

- `index.html`: o site inteiro (HTML, CSS e JavaScript, sem build).
- `img/`: fotos do estoque, das categorias, do topo e o vídeo do tour (`loja-tour.mp4`, montado com fotos do estoque).
- `.nojekyll`: arquivo vazio que o GitHub Pages precisa.

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (por exemplo, `sua-loja-veiculos`), público.
2. Envie para ele o `index.html`, a pasta `img` e o `.nojekyll`. No site do GitHub, use "Add file" e depois "Upload files", e arraste tudo.
3. Abra Settings, depois Pages. Em "Branch", escolha `main` e a pasta `/ (root)`, e clique em Save.
4. Depois de 1 ou 2 minutos, o site aparece em `https://SEU-USUARIO.github.io/sua-loja-veiculos/`.

## O que mudar para cada loja

Todo o resto (layout, fontes, seções, textos, animações, card, anúncio e painel do vendedor) fica igual.

### 1. Cores: 4 linhas no começo do `<style>` (`:root`)

| Variável | Para que serve | Como escolher | Coringa |
|---|---|---|---|
| `--ink` | fundo escuro (carregamento, topo, oferta, atendimento, rodapé) | a cor da marca escurecida, com 5 a 10% de luminosidade | `#070d1f` |
| `--navy` | cor da marca (favicon, degradês, tons do topo) | a cor da marca | `#14357f` |
| `--blue` | ação (botão principal, número das seções, sombra) | versão mais viva da marca. O texto branco por cima precisa de contraste de pelo menos 4,5:1 | `#2453d6` |
| `--blue2` | ação clara (hover, foco, brilhos, textos sobre o escuro) | o `--blue` clareado | `#4a7bff` |

Não mexa nas linhas "derivadas" (`--ink2` a `--ink5`, `--soft` a `--soft5`, `--tint`) nem nas outras cores do CSS: elas são calculadas a partir dessas 4 com `color-mix`. As cores neutras (papel, cartão, linha, texto, verde do WhatsApp) são iguais em todas as lojas.

### 2. Dados: bloco `S` no começo do `<script>`

| Campo | O que colocar | Coringa |
|---|---|---|
| `slug` | nome curto, sem espaço (separa os favoritos e os dados salvos de cada loja) | `sua-loja` |
| `name` | nome completo. O logo usa o nome sem a palavra "Veículos" | `Sua Loja Veículos` |
| `city` | cidade · UF | `Sua Cidade · UF` |
| `address` | endereço completo. O link "Ver no mapa" é feito a partir dele | `Rua Exemplo, 123 ...` |
| `hours` | horário | `Segunda a sexta ...` |
| `whatsapp` | 55 + DDD + número, só algarismos. **Tem que ser o que a própria loja divulga nos posts** | `5500000000000` |
| `phone` | telefone fixo, como deve aparecer | `(00) 0000-0000` |
| `cnpj` | **CNPJ conferido como ativo na Receita** | `00.000.000/0000-00` |
| `instagram` | link do perfil | `https://www.instagram.com/` |
| `rating` / `reviews` | nota e número de avaliações no Google | `4.8` / `120` |
| `promo` | frases da faixa animada, separadas por `·` | `Compra · Venda · Troca · Financiamento` |
| `credits` | de onde vêm as fotos próprias da loja (aparece antes da lista `FOTOS`) | texto do coringa |
| `aviso` | aviso de dados ilustrativos. Deixe `''` quando o estoque for real | aviso FIPE |

### 3. Listas logo abaixo do `S`

- `HIST`: fotos de "Direto do pátio", no formato `[foto, título, legenda]`. São 6 fotos, e a 3ª é a foto da loja (fica sem selo).
- `DEMO`: estoque de demonstração. Ano, km e preço inventados exigem o aviso de dados ilustrativos (campo `aviso`).
- `FOTOS`: créditos das fotos de terceiros, no formato `[foto, autor, licença, arquivo no Commons]`.

### 4. Pasta `img/`

- `hero-ram.jpg`: foto grande do topo (picape no escuro).
- `loja-tour.mp4` e `tcross-show.jpg`: vídeo do tour e a capa dele. Na loja real, use o vídeo e a fachada da loja e troque `tcross-show.jpg` por essa foto nas duas linhas `poster=` do `index.html`.
- As fotos do estoque e de `HIST`.

### 5. Opcional: painel do vendedor com Supabase

Em `const CFG={url:'',key:''}`, coloque a URL e a chave pública do projeto Supabase da loja. Sem isso, o painel funciona em modo demonstração, salvando no navegador.

## Avisos

- Os preços do estoque foram pensados para ficar perto da tabela FIPE, mas não foram conferidos um por um na tabela de hoje. São só ilustrativos, e o site mostra esse aviso no estoque e em cada anúncio.
- O botão de WhatsApp do coringa usa um número de exemplo (`5500000000000`), que não abre conversa. Se quiser que as lojas falem com você ao testar, coloque o seu número no campo `whatsapp`.
- As fotos do Commons com licença CC BY-SA exigem crédito. Não apague a lista `FOTOS` enquanto usar essas fotos.
