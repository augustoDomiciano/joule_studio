1 - Mostre os agentes que você construiu.

  R - Aqui é somente mostrar os dois agentes que foram criados, o Agente do zero e o que foi Estendido.


2 - Abra o agente e mostre o escopo e o comportamento esperado.

  R - Aqui ele passou novamente o escopo que foi passado no prompt. Reforçando que é um read-only.


3 - Agente Conversasional x Autonomo: quando usar cada um?

  R - Conversasional orienta e sugere, a pessoa decide. 
      Autônomo executa sozinho, dentro de escopo e regras. Para tarefas bem definidas, repetitiva e com regra. Exemplo: aprovar pedido de compra de baixo valor.


4 - Mostre os objetivos de negocio e os criterios de sucesso.

  R - Aqui ele mostra simplesmente que os business goals que foram gerados nos PRD:
      <img width="1667" height="425" alt="image" src="https://github.com/user-attachments/assets/1f330507-09bd-4f8c-a099-7d0df64ae00a" />


5 - Explique os marcos principais do agente.

  R - Aqui ele mostra os key milestones:
      <img width="1444" height="368" alt="image" src="https://github.com/user-attachments/assets/60a8adda-24a7-4bf8-a37b-094e02e5a04d" />


6 - Onde estão os guardrails e os fail-safes?

  R - Aqui ele mostra a tela:
      <img width="1161" height="280" alt="image" src="https://github.com/user-attachments/assets/adcb1b34-cb7e-4600-9bb1-2feff83ca722" />


7 - E se o Barton quisesse incluir as ordens de venda em aberto?

  R - Adicionar no key milestone e no guardrails.


8 - Se o agente falhar, como você investigaria?

  R - Observabilidade: logs, trilhas e metricas
      Classificar: contexto, regra, integração ou LLMs
      Isolar, reproduzir e corrigir na causa raiz


9 - Rode uma revisão completa de cliente no Preview.

  R - Primeiro ele pega o customer:
      <img width="1703" height="973" alt="image" src="https://github.com/user-attachments/assets/f30d8644-e8a0-4638-9b2d-619e9cf4a6d8" />
      Ai ele pede para fazer uma customer review do cliente selecionado:
      <img width="1529" height="357" alt="image" src="https://github.com/user-attachments/assets/798619f5-3e7e-4541-bf51-2a13848f4cfb" />


10 - Quais capabilities ele usou? E em uma pergunta só de faturamento?

  R - ?


11 - Qual a diferença entre info, warning e error?

  R - info: é somente uma informação, não é necessário nenhuma atuação
      warning: precisa ser avaliado se alguma ação é necessaria
      error: precisa ser avaliado e corrigido obrigatoriamente


12 - Por que estender o agente SAP em vez de criar um novo?

  R - Pois o agente já esta funcionando, e estender é o caminho mais facil.


13 - Onde está o objetivo de reduzir o escalonamento?

  R - Aqui está, o objetivo é reduzir de 2horas para 15 minutos:
  <img width="1754" height="244" alt="image" src="https://github.com/user-attachments/assets/83296cd5-474e-4948-b541-e0f55e4c190e" />


14 - Quais são os requisitos obrigatórios?

  R - Aqui ele lista:
      <img width="1697" height="518" alt="image" src="https://github.com/user-attachments/assets/7583fe49-5d37-482f-ae4a-0e03bb44cb82" />


15 - Quais guardrails a extensão tem?

  R - Aqui estão os guardrails:
      <img width="1462" height="249" alt="image" src="https://github.com/user-attachments/assets/4e390f0d-6a31-4bbd-b70b-6fd4fe3e4aef" />


16 - Mostre os testes da extensão.

  R - No caso ele não tinha nenhum teste.


17 - Como você testaria cada regra?

  R - 
  Regra 1 - erro sem alto valor e alto valor sem erro
  Regra 2 - perto do prazo(positivo) e longe(negativo)
  Regra 3 - Tarefa atrasada e sem tarefas dependentes
  Falha - Problema no requisito, investigar


PARTE 2

1 - O que autonomo significa na visão da SAP?

  R - Proativo e ciente do contexto
      Pessoa no circuito onde importa
      Sempre dentro de limites, com governança e auditoria
      Um espectro: conversasional, semi e totalmente autonomo


2 - Por que a extensão não deve lançar nem aprovar sozinha?

  R - Passaria por cima da validação e da autorização da SAP
      Auditora confusa: foi a pessoa ou a IA?
      Lançamento é irreversível; sugerir, mas não mudar nada
      Estorno já é um documento novo


3 - O que acontece quando a SAP atualiza o agente base?

  R - A extensão depende da interface e do comportamento base
      Compativel: segue funcionando, mas confira
      Mudança que quebra: extensão pode parar
      Regressão completa, todos os cenarios
      Decida: mantter, daptar ou aposentar


4 - Quem é o dono dos guardrails?

  R - SAP: é dona do framework, runtime e comportamento padrão
      Quem desenvolve: implementa na extensão
      Dono do processo: define os guardrails


5 - O que é o SAP AI Agent Hub?

  R - Catalogo e gestão central de todos os agentes
      Problema: fragmentação, duplicidade e pouca visibilidade
      Governança, acesso e ciclo de vida em um lugar


6 - O que são A2A e MCP?

  R - A2A: agentes conversando com agentes
      MCP: agentes ligados a dados e ferramentas
      Agentes especializados, ao invés de um agente monotitico
      Sem dependencia de fornecedor, governança mais complexa


7 - Com 12 agentes, como manter a governança?

  R - Agent Hub como camada unica de governança
      Catalogo, acesso, monitoramento e ciclo de vida

8 - Em compras: o que é autonomo e o que é conversasional?

  R - Autonomo: conciliar fatura e pedido, aprovar abaixo do limite
      Conversacional: escolher fornecedor, negociar alto valor
      Caracteristicas: repetivivo e de baixo risco (autonomo). Julgamento e regulação (conversacional)


9 - Funcionou no teste e falha em produção. E agora?

  R - Comparar as entradas de teste e de produção.
      Dados reais, conexões MCP, versão do modelo
      Traces de execução e diferenças de ambiente
      Isolar, reproduzir, corrigir e monitorar


10 - Agente proprio x agente da SAP estendido: como muda na governança?

  R - ?


11 - AI deve apoiar a decisão humana em processos regulados. Isso conflita com agentes autonomos?

  R - 
