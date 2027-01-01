<p><img src="assets/capa.svg" width="100%" alt="Gustavo Nascimento, desenvolvedor de integrações, ERP e back-end. Animação: um pedido pago na loja falha no mapeamento da forma de pagamento, volta para uma nova tentativa e é registrado no ERP."></p>

Faço sistemas diferentes conversarem: loja virtual, ERP, banco de dados e automações. A animação acima resume um caso real. O pedido estava pago na loja e não chegava ao ERP. Segui o caminho dele da resposta da API até o banco, encontrei a falha no mapeamento da forma de pagamento e conferi a entrada do primeiro pedido depois da correção.

**Busco uma posição de desenvolvedor pleno ou sênior em integrações ou back-end, com Java, n8n, Angular e APIs.** Moro em Ribeirão Preto, SP.

[**LinkedIn**](https://www.linkedin.com/in/guga-nascimento) &nbsp;|&nbsp; [**guganascimento001@gmail.com**](mailto:guganascimento001@gmail.com)

## Projeto em destaque: Gestão de Obras

ERP para construtoras, do orçamento ao pagamento. O gestor compara cotações, emite pedidos, mede contratos e acompanha o saldo de cada obra sem contar a mesma despesa duas vezes.

- **Dados de cada empresa isolados no próprio banco.** O PostgreSQL recusa o acesso a dados de outra empresa, mesmo que a API erre.
- **Sem cobrança duplicada.** Se dois envios iguais chegam ao mesmo tempo, só um documento é criado.
- **230 testes automatizados na API**, com casos de concorrência, permissões e isolamento entre empresas.

<p><a href="https://github.com/Guga-Nascimento/gestao-obras-erp"><img src="assets/gestao-de-obras.png" width="100%" alt="Painel financeiro do Gestão de Obras com contas a pagar, pagamentos realizados e saldo das contas"></a></p>

<details>
<summary><strong>Ver a comparação de cotações e as decisões técnicas</strong></summary>
<br>

<p><img src="assets/comparativo-cotacoes.png" width="100%" alt="Comparativo de duas cotações de materiais com frete, desconto e prazo de entrega"></p>

- Dois papéis de acesso: o administrador cadastra e aprova; o membro consulta. A regra vale na tela, na API e no banco.
- Testei a recuperação: restaurei o backup em outro banco e conferi as 41 tabelas, os vínculos e os saldos.
- Feito com TypeScript, React, Fastify, PostgreSQL, Docker e Playwright.

</details>

[**Ver o código e as decisões técnicas**](https://github.com/Guga-Nascimento/gestao-obras-erp)

*Funciona em ambiente local. As telas usam dados fictícios.*

## Experiência

**Citel, desenvolvimento de integrações**, set. de 2026 – o momento
<br>Integro ERP e e-commerce: produtos, preços, estoque, pedidos e cancelamentos. Trabalho com n8n, JavaScript, APIs REST, SQL e Java.

**Consultoria TOTVS Datasul, regime PJ**, mai. de 2022 – dez. de 2025
<br>Desenvolvi telas em Angular, TypeScript e PO-UI e APIs REST em Progress OpenEdge. Entreguei de ponta a ponta a integração entre uma plataforma de cadastro de materiais e o ERP, e um módulo de inspeção de qualidade com telas, API e tabelas próprias.

## Problemas que já resolvi

| Desafio | O que fiz |
| :--- | :--- |
| **Respeitar o limite de chamadas das APIs** | Projetei um controle por plataforma e por cliente para o erro HTTP 429, com espera e repetição segura. A solução virou padrão nas integrações da empresa. |
| **Trocar uma integração legada por APIs** | Comparei os cadastros dos dois sistemas, simulei as alterações e liberei uma rotina por vez. |
| **Impedir que um erro prenda a fila de pedidos** | Implementei intervalos e limites de tentativas, para a operação se recuperar de falhas temporárias. |
| **Fazer dois sistemas concordarem sobre os dados** | Identifiquei campos definidos como número em um contrato e esperados como texto no outro, e apoiei a equipe parceira na correção. |
| **Limpar imagens duplicadas de um catálogo** | Criei uma rotina que preserva a foto principal, separa os casos duvidosos para revisão e continua de onde parou. |

## Tecnologias e onde usei cada uma

<p><img src="assets/tecnologias.svg" width="100%" alt="ERP corporativo, em produção de 2022 a 2025: Progress OpenEdge, TOTVS Datasul, PO-UI e Angular. Integrações, em produção hoje: n8n, JavaScript, APIs REST e SQL. Aplicações web, em produto próprio: TypeScript, React, Fastify, PostgreSQL e Docker. Back-end Java, no trabalho e em projetos: Java 17, Spring Boot, JPA, OAuth2 e JWT."></p>

## Outros projetos

### Monitoramento de integrações

API em Java e portal web para acompanhar pedidos entre plataformas e ERP. A equipe vê em que ponto cada integração parou, identifica a causa do erro e reprocessa o pedido sem mexer no banco.

- **API em Java 17 e Spring Boot**, com autenticação JWT e uma permissão para cada perfil de usuário.
- **Portal em React e TypeScript**, com login corporativo e telas diferentes por perfil.
- **Testes automatizados** nas regras de negócio, nas rotas e nas permissões.

*Projeto profissional. O código é privado.*

### Site da CasaDigitalRP

Site da minha empresa de automação, do código à publicação. Comecei com HTML, CSS e JavaScript puros e depois migrei para Astro, TypeScript e Tailwind, com publicação automática na Cloudflare.

<p><a href="https://casadigitalrp.com.br"><img src="assets/site-casadigitalrp.png" width="100%" alt="Página inicial do site da CasaDigitalRP"></a></p>

[Abrir o site](https://casadigitalrp.com.br) &nbsp;|&nbsp; [Ver o código](https://github.com/casadigitalrp-create/CasaDigitalRP)

### DSCommerce

API de comércio eletrônico em Java 17 e Spring Boot 4, com catálogo paginado, pedidos, validação e acesso por perfil com OAuth2 e JWT. Tem 46 testes automatizados, que cobrem regras de negócio, validação e permissões. Desenvolvi durante a formação da DevSuperior.

[Ver o código](https://github.com/Guga-Nascimento/DSCommerce)

## Formação acadêmica

| Curso | Instituição | Período |
| :--- | :--- | :--- |
| Pós-graduação em Engenharia de Software | Faculdade Metropolitana | ago. de 2025 – ago. de 2026 |
| Pós-graduação em Administração de Banco de Dados | Faculdade Metropolitana | ago. de 2024 – ago. de 2025 |
| Pós-graduação em Ciência de Dados e Big Data Analytics | Faculdade Metropolitana | ago. de 2024 – ago. de 2025 |
| Análise e Desenvolvimento de Sistemas | Estácio | out. de 2021 – abr. de 2024 |

## Certificados

| Curso | Emissão | Carga horária |
| :--- | :--- | :--- |
| Java Spring Professional, DevSuperior | fev. de 2024 | 120 h |
| Santander Bootcamp 2023, Backend Java, DIO | set. de 2023 | 88 h |
| Formação Java Developer, DIO | jul. de 2023 | 76 h |
| HTML5, CSS, JavaScript e PHP, Estácio | ago. de 2023 | 170 h |
| [Intensivão Progress](https://inovacademia.curseduca.pro/verify/0699613702f50fc12f0832d5b8b476b05974cda8), InovAcademia | nov. de 2025 | 8 h |
| [Criando API REST no TOTVS Datasul](https://inovacademia.curseduca.pro/verify/10c95b4d00e81b90620f634a095f2dac6e4b0a13), InovAcademia | nov. de 2025 | 7 h |

Também concluí a formação em Progress da InovAcademia, com 140 h.

<details>
<summary><strong>Ver os cursos de base</strong></summary>
<br>

| Curso | Emissão | Carga horária |
| :--- | :--- | :--- |
| Programação Orientada a Objetos com Java, DIO | ago. de 2023 | 13 h |
| [Programação em C do básico ao avançado](https://ude.my/UC-e22832ad-786a-446d-818c-165779d587ed), Geek University | nov. de 2022 | 24 h |
| Git e GitHub Essencial para o Desenvolvedor, Geek University | set. de 2022 | 12,5 h |
| [Arquitetura de Redes](https://ude.my/UC-e4f228dd-cbbb-4289-874d-a9be01885b8d), Udemy | fev. de 2022 | 20,5 h |
| [Manutenção de Computadores](https://ude.my/UC-adc0f431-850b-42a7-9fa4-63b0565145b2), Udemy | jan. de 2022 | 27 h |
| [Linux Completo para Usuário Comum ou Desenvolvedor](https://ude.my/UC-4a868555-546b-4218-8dd3-16359c4b3dca), Geek University | dez. de 2021 | 15,5 h |

</details>

## Vamos conversar

Se a sua equipe precisa de alguém que investigue a causa antes de propor a correção, me chame no [LinkedIn](https://www.linkedin.com/in/guga-nascimento) ou por [e-mail](mailto:guganascimento001@gmail.com).
