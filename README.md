# 🎬 Catálogo de Filmes Acessível

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Acessibilidade Web](https://img.shields.io/badge/A11y-Acessibilidade-005A9C?style=for-the-badge&logo=w3c&logoColor=white)

## 📌 1. Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em desenvolvimento front-end, durante minha formação em **Desenvolvimento de Sistemas**. 

O objetivo principal foi construir uma interface de catálogo cinematográfico funcional, visualmente organizada e, acima de tudo, inclusiva. Mais do que apenas exibir dados na tela, foquei em estruturar uma aplicação que respeitasse os padrões da web moderna (W3C), garantindo uma boa experiência tanto para usuários convencionais quanto para pessoas que utilizam tecnologias assistivas.

---

## 🎯 2. O que o Projeto Faz

A página apresenta uma curadoria de filmes organizada de forma tabular e intuitiva, dividida em duas seções principais:

* **Filmes em Catálogo:** Tabela principal listando títulos em cartaz ou previstos, exibindo cartaz, título, data de lançamento, período de exibição, elenco, sinopse completa, player de trailer incorporado (YouTube) e faixa de áudio com a transcrição da sinopse.
* **Filme em Destaque:** Seção dedicada com identidade visual diferenciada para destacar um grande lançamento futuro, mantendo a mesma riqueza de informações multimídia.

---

## 🛠️ 3. Tecnologias e Tomada de Decisão

* **HTML5**
* **CSS3** (Arquitetura modular com `reset.css`, `design_system.css` utilizando *CSS Custom Properties* / Design Tokens e `style.css` com metodologia BEM).

**Por que escolhi construir com base nativa (Vanilla)?**  
Como desenvolvedor em formação, acredito que dominar os fundamentos da web é indispensável antes de abstrair problemas com ferramentas externas. Optei por não utilizar frameworks ou bibliotecas CSS/JS neste projeto para garantir:
1. **Domínio dos fundamentos:** Controle total sobre o *box model*, especificidade, variáveis nativas e semântica pura.
2. **Código leve e performático:** Zero dependências externas, resultando em carregamento instantâneo e baixo consumo de recursos.
3. **Escalabilidade visual:** A criação de um arquivo exclusivo para *Design Tokens* (`design_system.css`) demonstra preocupação com manutenção e padronização de cores, tipografia e espaçamentos.

---

## ♿ 4. Boas Práticas (HTML Semântico e `aria-label`)

A qualidade técnica do código foi pensada para atender critérios de **SEO**, **manutenibilidade** e **Acessibilidade (A11y)**:

* **HTML Semântico:** Utilizei tags estruturais como `<header>`, `<main>` e `<section>` para delimitar claramente a hierarquia da página. Nas tabelas de dados, apliquei corretamente `<thead>`, `<tbody>`, `<tfoot>` e o atributo `scope="col"` nos cabeçalhos (`<th>`), permitindo que mecanismos de busca e navegadores compreendam a relação exata entre colunas e células.
* **Acessibilidade com `aria-label` e textos alternativos:** Para garantir uma navegação fluida via leitores de tela (como NVDA ou VoiceOver), adicionei o atributo `aria-label` nas tabelas (`aria-label="Tabela Catálogo de Filmes"`) e nos players de `<audio>`, descrevendo exatamente qual filme está sendo reproduzido. Além disso, todas as imagens possuem o atributo `alt` descritivo e os `<iframe>` de vídeo contam com títulos identificadores.

---

## 💻 5. Como Executar Localmente

Para visualizar e testar o projeto na sua máquina, siga os passos abaixo:

### Passo 1: Clonar o repositório
Abra o terminal e execute o comando:
```bash
git clone https://github.com/rebeca-magri/catalogo_de_filmes.git
```

### Passo 2: Abrir no VS Code e rodar com o Live Server
Para evitar bloqueios de carregamento de mídia local (áudios e iframes) pelos navegadores modernos, recomendo rodar o projeto através de um servidor local:

1. Abra a pasta do projeto no **Visual Studio Code**.
2. Vá até a aba de **Extensões** no menu lateral esquerdo (ou pressione `Ctrl + Shift + X`).
3. Pesquise por **Live Server** (desenvolvida por *Ritwick Dey*) e clique em **Instalar**.
4. Após a instalação, abra o arquivo `index.html`, clique com o botão direito em qualquer lugar do código e selecione **"Open with Live Server"** (ou clique no botão **"Go Live"** no canto inferior direito da barra de status do VS Code).
5. O projeto será aberto automaticamente no seu navegador padrão.

---

## 📬 6. Contato

Estou aberto a oportunidades de estágio, vagas júnior e conexões na área de tecnologia. Vamos conversar!

* **LinkedIn:** [Rebeca Magri - LinkedIn](https://www.linkedin.com/in/rebeca-magri/)
* **GitHub:** [Rebeca Magri - GitHub](https://github.com/rebeca-magri)