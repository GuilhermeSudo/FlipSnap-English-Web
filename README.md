# FlipSnap-English-Web

# FlipSnap English

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-gold?style=for-the-badge)
![Licença](https://img.shields.io/badge/licença-MIT-blue?style=for-the-badge)

Aplicação web interativa de aprendizado de inglês voltada para falantes de português (`pt-BR`), construída como um **arquivo único (`index.html`)** com visual azul-marinho e dourado de alto contraste, layout responsivo e banco de conteúdo embutido e compactado (`window.FLIP_BANK` via `fflate` + `gunzipSync`).

---

## Sobre o projeto

O **FlipSnap English** transforma o estudo de inglês em rodadas rápidas e envolventes direto no navegador — sem instalações complicadas. Com uma professora virtual que reage ao seu desempenho, ele combina um shell *mobile-first* com adaptação para telas amplas de desktop (até `1440px`), navegação inferior fixa e um dashboard inicial pensado para caber na viewport sem cortes.

---

## Principais funcionalidades

- **Arquitetura single-file:** HTML, CSS e scripts reunidos em um único `index.html`, sem dependências externas obrigatórias de build.
- **Banco de dados embutido:** descompressor `fflate` inline e `window.__unz` para carregar o conteúdo comprimido em gzip/base64.
- **Dashboard inicial responsivo:** faixa de fluência, seletor compacto de níveis (grade de 3 colunas), meta diária, plano, botão de jogar e área de maestria.
- **Exercícios e revisão:**
  - Montagem e ordenação de frases com banco de palavras (`.wb` e `.chip`).
  - Telas dedicadas para configuração de rodada (`.fs-round-setup`), lembrança (`#rcw`), confirmação (`.cfm`), Sparks (`#fx`) e fala (`#spk` com indicador de microfone `.mic`).
  - Painel comparativo de correção (`.order-review`) exibindo sua tentativa lado a lado com a resposta correta, tradução e controles de áudio.
- **Feedback visual que motiva:** acertos, erros, combos, XP flutuante, flashes e animações da professora.
- **Acessibilidade e responsividade:** suporte a `prefers-reduced-motion`, `safe-area-inset-bottom`, variáveis CSS para temas e ajustes de altura para telas compactas.

---

## Estrutura do repositório

```text
.
├── index.html   # Estilos temáticos/responsivos, descompressor fflate, poster de boot, #app e payload #bank-data
└── README.md    # Documentação do projeto
```

---

## Como executar localmente

Como o projeto está encapsulado no `index.html`, basta servir o diretório com qualquer servidor HTTP estático (recomendado para evitar restrições de áudio e microfone do navegador):

1. Clone o repositório:
   ```bash
   git clone [https://github.com/SEU-USUARIO/flipsnap-english.git](https://github.com/SEU-USUARIO/flipsnap-english.git)
   cd flipsnap-english
   ```

2. Inicie um servidor local:
   ```bash
   python3 -m http.server 8080
   ```

3. Abra `http://localhost:8080/index.html` no navegador.

---

## Notas técnicas e limitações

- Recursos de áudio e microfone (`.mic`) dependem de permissões do navegador e contexto seguro (`HTTPS` ou `localhost`).
- O código JavaScript principal de aplicação (renderização das abas, TTS/áudio, reconhecimento de fala e persistência) está empacotado junto ao payload `#bank-data` e avaliado em tempo de execução via `window.__unz`.

---

## Como contribuir

Contribuições são muito bem-vindas! Se quiser ajudar a melhorar o FlipSnap English:

1. Faça o **fork** do projeto.
2. Crie uma branch para sua melhoria:
   ```bash
   git checkout -b feature/minha-melhoria
   ```
3. Faça o commit das alterações:
   ```bash
   git commit -m "feat: adiciona minha melhoria"
   ```
4. Envie para o seu fork:
   ```bash
   git push origin feature/minha-melhoria
   ```
5. Abra um **Pull Request** descrevendo o que foi alterado.

Sugestões de bugs, melhorias de acessibilidade, novos exercícios ou ajustes de interface podem ser enviadas abrindo uma **Issue**.

---

## Licença

Este projeto está sob a licença **MIT**. Veja o arquivo `LICENSE` para mais detalhes (ou substitua esta seção pela licença escolhida).
