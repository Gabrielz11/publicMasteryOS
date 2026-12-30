# MasteryOS

**Plataforma privada de estudos para vários usuários: planos, sessões de foco, banco de questões com repetição espaçada e simulados.**
Feita com Java 21, Spring Boot, PostgreSQL e um frontend JavaScript sem dependências.

🇺🇸 [Read in English](README.md)

![Visão geral do MasteryOS: totais do dia, cronômetro, metas e plano de estudo](screenshots/overview-pt.png)

> [!NOTE]
> Esta é a **vitrine pública** de um projeto privado. Aqui estão a arquitetura, as principais decisões de engenharia e os prints. O código-fonte, o endereço do sistema e a configuração continuam privados. Os prints mostram a interface real com **dados fictícios**.

## Resumo

| | |
|---|---|
| **Backend** | Java 21, Spring Boot 3.5, Spring Security, JDBC, Flyway |
| **Banco** | PostgreSQL com row level security e JSONB |
| **Frontend** | JavaScript puro (ES modules), sem dependências em produção, PWA instalável, inglês e português |
| **Login** | Cloudflare Access; o backend valida o token assinado em cada requisição |
| **Testes** | 432 testes automatizados: 225 de frontend, 98 unitários de backend e 109 de integração com PostgreSQL real em contêiner |
| **Entrega** | Docker, GitHub Actions |
| **Situação** | Em uso privado na nuvem desde dezembro de 2026 |

## Destaques técnicos

- **Isolamento em duas camadas:** cada consulta filtra pelo usuário logado, e o row level security do PostgreSQL aplica a mesma regra se alguma consulta esquecer.
- **Sem sobrescrita silenciosa:** dois aparelhos editando o mesmo workspace recebem um conflito explícito.
- **Histórico fiel:** editar uma questão cria uma nova versão; as tentativas antigas mantêm a versão respondida.
- **Repetição segura:** reenviar uma requisição não registra a resposta nem a revisão duas vezes.
- **Não inicia se estiver inseguro:** sem autenticação configurada ou sem conexão verificada com o banco, a aplicação não sobe em produção.

Detalhes, em inglês: [arquitetura](docs/architecture.md) e [decisões de engenharia](docs/decisions.md). As demais telas estão no [README em inglês](README.md#screens).

## Autor

**Gabriel Vaz Aires**, engenheiro de software backend · [LinkedIn](https://www.linkedin.com/in/gabrielvazaires/) · [GitHub](https://github.com/Gabrielz11)

Posso apresentar o código e o sistema funcionando em uma chamada.

© 2026 Gabriel Vaz Aires. Todos os direitos reservados.
