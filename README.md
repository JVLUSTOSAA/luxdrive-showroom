# LuxDrive | Concessionária Premium (Showroom Digital)

Plataforma digital (showroom virtual) voltada para a exposição e comercialização de veículos de luxo e superesportivos, permitindo aos clientes inspecionar detalhes técnicos e visuais em 3D diretamente pelo navegador e entrar em contato para negociação.

---

## 1. Visão Geral, Propósito e Engajamento do Usuário

### Sobre o que é o site e para que ele serve
O projeto consiste em um showroom virtual voltado para a exposição e comercialização de veículos de luxo e superesportivos. Embora o sistema esteja em fase de protótipo funcional, seu objetivo principal é oferecer uma experiência imersiva de inspeção veicular à distância. Por meio da tela, potenciais compradores conseguem analisar os automóveis em profundidade — observando linhas, proporções e detalhes estéticos — antes de entrarem em contato direto para iniciar uma negociação e concluir a compra.

### Identidade Visual
O design da interface foi construído sobre uma paleta de alto contraste dominada pelas cores **preto/azul-escuro** e **amarelo/dourado**:
* **Preto / Azul-Escuro (`#0f172a`):** Utilizado como cor predominante de fundo para transmitir exclusividade, sofisticação, modernidade e destacar o brilho e o contorno dos veículos.
* **Amarelo / Dourado (`#D4AF37`):** Aplicado estrategicamente em detalhes visuais, títulos de destaque e botões de ação (*Call-to-Action*), remetendo à esportividade, prestígio e guiando o olhar do visitante para as áreas mais importantes da página.

### Como o usuário se mantém engajado
Diferente de sites automotivos tradicionais que dependem apenas de galerias estáticas, o engajamento nesta plataforma é impulsionado pela interatividade:
* **Exploração em 3D:** O visitante assume o controle da visualização ao passar o cursor sobre os veículos, acionando a abertura interativa que revela o interior, o motor e as especificações.
* **Curiosidade e Descoberta:** A possibilidade de examinar modelos de alto padrão estimula a navegação entre diferentes veículos do catálogo.
* **Transição fluida para a negociação:** Ao despertar o interesse visual no modelo, o usuário encontra atalhos acessíveis para iniciar uma conversa comercial sem burocracia.

---

## 2. Recursos e Elementos do Site

* **Cabeçalho (Header) e Barra de Navegação:** Estrutura superior minimalista contendo a identidade visual da marca e links de acesso rápido às principais seções (*Início*, *Showroom* e *Contato*), além de alternância entre modo claro e escuro.
* **Seção de Destaque (Hero Section):** Área de impacto em tela cheia com carrossel automático, combinando fundo escuro, tipografia em destaque e apresentação visual de veículos de luxo.
* **Visualizador Interativo 3D:** Recurso central da plataforma que simula a abertura das portas do veículo em perspectiva 3D (`rotateY`), revelando a engenharia interna e a ficha técnica.
* **Vitrine / Catálogo de Veículos:** Seção organizada para exibir os modelos disponíveis (Ferrari F8 Tributo, Porsche 911 GT3, McLaren 720S e Rolls-Royce Ghost).
* **Botões de Chamada para Ação (CTAs):** Elementos destacados em dourado/amarelo (*"Explorar Coleção"*, *"Negociar"*, *"Enviar Mensagem"*) projetados para converter visitantes em clientes.
* **Área de Contato e Negociação:** Canal dedicado com informações institucionais e formulário direto para envio de propostas e dúvidas.

---

## 3. Partes Fundamentais do Site (Detalhamento Visual)

> **Nota:** Para exibir imagens no GitHub, suba os prints na pasta do repositório (ex: `prints/home.png`) e atualize os caminhos abaixo.

### 3.1. Tela Inicial (Home / Banner Principal)
Esta é a porta de entrada da plataforma. Nela, aplica-se a identidade visual em escuro e dourado para criar uma atmosfera de exclusividade logo nos primeiros segundos, direcionando o usuário rapidamente para a coleção.

### 3.2. Catálogo / Seleção de Veículos
Nesta seção, o usuário visualiza as opções de carros de luxo disponíveis no sistema. Cada item funciona como um cartão interativo que permite escolher qual automóvel explorar mais a fundo.

### 3.3. Visualizador de Modelo 3D (Inspeção Detalhada)
Funcionalidade principal do site: ao interagir com o cartão do veículo, as duas metades da imagem externa abrem-se em perspectiva 3D, revelando o motor/interior, potência, aceleração e valor.

### 3.4. Seção de Contato e Negociação
Responsável pela conversão comercial do site. Após analisar o veículo, o cliente utiliza esta área para enviar seus dados e iniciar o atendimento com a equipe de vendas.

---

## 4. Fundamentos de Design, UI/UX, Acessibilidade e Cores

O desenvolvimento de aplicações web modernas exige um planejamento centrado no ser humano, capaz de unir estética, clareza e inclusão. Enquanto a **UI (User Interface)** concentra-se na camada visual e interativa (tipografia, botões, espaçamentos e animações), a **UX (User Experience)** abrange toda a jornada de navegação, garantindo fluidez através do cabeçalho fixo e do rolamento suave (`scroll-smooth`).

Para assegurar a **usabilidade**, aplicam-se as **heurísticas de Nielsen**:
* **Visibilidade do estado do sistema:** Alertas imediatos exibidos após o envio dos formulários de acesso ou contato e feedback visual nas transições.
* **Correspondência entre o sistema e o mundo real:** Nos cartões do showroom, a abertura em perspectiva 3D (`rotateY`) simula as portas reais de um automóvel revelando o seu interior.
* **Prevenção de erros e liberdade:** Validação nativa nos campos obrigatórios (`required` e `type="email"`), além da possibilidade de alternar entre temas claro e escuro ou fechar o modal clicando fora dele.

Em relação à **acessibilidade (WCAG)**, o código emprega HTML5 semântico (`<header>`, `<main>`, `<section>`, `<article>`, `<footer>`), atributos `aria-label` em botões com ícones para leitores de tela e alto contraste entre texto e fundo. Sob a ótica da **psicologia das cores** e do **branding**, o contraste entre os tons escuros (`#0f172a`) e o dourado metálico (`#D4AF37`) transmite exclusividade, sofisticação e energia esportiva.

---

## 5. Referências, Ferramentas e Tecnologias Aplicadas

* **Linguagens Web:** HTML5, CSS3 (3D Transforms) e JavaScript (ES6+).
* **Frameworks e Bibliotecas:** Tailwind CSS (via CDN), Font Awesome 6.4.0 e Google Fonts (*Playfair Display* e *Inter*).
* **Inteligência Artificial:** Google Gemini (apoio na estruturação do código-fonte e organização da documentação).
* **Recursos Visuais e Documentação:** Fotografias automotivas (Unsplash, ClassicDriver, TopGear, HDCarWallpapers, AutoEvolution), MDN Web Docs e diretrizes W3C (WCAG).

---

## 6. Como Executar o Projeto

1. Faça o download ou clone este repositório.
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari).
```[cite: 1]

