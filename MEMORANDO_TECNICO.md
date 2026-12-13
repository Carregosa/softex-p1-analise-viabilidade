# MEMORANDO TÉCNICO — ANÁLISE DE VIABILIDADE DE IA (P1)

**Para:** Coordenação de Operações de TI / NOC-SOC  
**De:** Paulo Roberto Carregosa Luiz  
**Data:** 13 de dezembro de 2026  
**Assunto:** Viabilidade Técnica, Operacional e de Segurança para Adoção de LLMs na Triagem de Incidentes

---

## 1. Resumo Executivo
Este memorando avalia a viabilidade da adoção de Modelos de Linguagem Grandes (LLMs) na operação de monitoramento e suporte técnico (NOC/SOC). Embora a IA generativa acelere a leitura de logs e relatos em texto livre, testes controlados indicam que seu uso irrestrito pode introduzir riscos de alucinação operacional e exposição de dados sensíveis (LGPD).

- **Onde utilizar IA (com revisão humana):** Recomenda-se o uso assistivo na **Funcionalidade 1 (Sumarização e Classificação Inicial de Chamados)**, gerando rascunhos de triagem que devem ser validados por um analista antes do registro oficial.
- **Onde não utilizar IA:** Recomenda-se **não utilizar LLMs** na **Funcionalidade 2 (Verificação de SLA e Escalonamento por Severidade)**, pois regras determinísticas (Zabbix/Python) entregam precisão exata sem custo de tokens, e **não implementar nas condições atuais** a **Funcionalidade 3 (Execução Autônoma de Comandos de Remediação e Resposta Direta a Clientes)** devido ao risco elevado de indisponibilidade e vazamento de dados.
- **Recomendação sobre Piloto:** Recomenda-se um **piloto controlado de 4 semanas** restrito à Funcionalidade 1, operando em modo assistivo (*shadow*), com dados anonimizados e supervisão humana obrigatória em todas as saídas.

---

## 2. Análise das Funcionalidades

### Funcionalidade 1: Sumarização e Classificação Inicial de Relatos de Incidentes
- **Objetivo:** Converter relatos longos e desestruturados enviados por clientes ou e-mails em um resumo técnico padronizado e sugerir a categoria do incidente (Rede, Banco de Dados, Acesso/Identidade, Infraestrutura).
- **Entrada:** Texto livre do chamado ou descrição inicial do evento.
- **Resultado esperado:** Estrutura curta contendo resumo em até 2 linhas, categoria sugerida e evidências extraídas do texto.
- **Possível uso de IA:** LLM atuando como assistente de leitura e estruturação semântica.
- **Alternativa mais simples:** Formulário web com campos obrigatórios de seleção (*dropdown*) para o solicitante preencher.
- **Principais riscos:** Inferência de causa raiz inexistente (alucinação) e envio de dados pessoais (nomes, e-mails, IPs internos) para API externa.
- **Recomendação:** Usar IA com revisão humana.

### Funcionalidade 2: Cálculo de Prazo de SLA e Roteamento de Escalonamento
- **Objetivo:** Definir o tempo máximo de atendimento (SLA) e qual fila técnica deve receber o chamado com base no nível de criticidade e horário.
- **Entrada:** Código do contrato, severidade (`P1` a `P4`) e timestamp de abertura.
- **Resultado esperado:** Horário limite exato de atendimento e fila de destino.
- **Possível uso de IA:** Prompt contendo a tabela de contratos para o modelo calcular prazos e decidir a fila.
- **Alternativa mais simples:** Regras determinísticas via script Python, SQL ou gatilhos nativos da ferramenta de ITSM/Zabbix.
- **Principais riscos:** Erros aritméticos em fusos horários/janelas comerciais, latência desnecessária e custo recorrente por requisição.
- **Recomendação:** Usar solução não baseada em IA.

### Funcionalidade 3: Resposta Automática ao Cliente e Sugestão de Comandos em Produção
- **Objetivo:** Responder diretamente ao cliente final com status técnico e gerar scripts/comandos para resolução imediata de alertas.
- **Entrada:** Alerta de monitoramento e histórico do cliente.
- **Resultado esperado:** Comunicação oficial enviada ao cliente e comando pronto para execução.
- **Possível uso de IA:** Agente autônomo conectado ao canal de atendimento e à base de runbooks.
- **Alternativa mais simples:** Templates de comunicação aprovados pela gestão e runbooks estáticos validados pela engenharia.
- **Principais riscos:** Envio de informações incorretas ao cliente, injeção de prompt (*prompt injection*) via texto do chamado e geração de comandos destrutivos.
- **Recomendação:** Não implementar nas condições atuais.

---

## 3. Funcionamento e Limitações dos LLMs
Modelos de Linguagem Grandes geram respostas prevendo estatisticamente o próximo token com base em padrões de treinamento, sem compreensão real da infraestrutura ou garantia factual:

1. **Natureza Probabilística vs. Determinismo:** Na **Funcionalidade 2**, o modelo não executa lógica matemática rígida; ele aproxima padrões textuais, o que pode gerar erros em cálculos de janela de SLA.
2. **Alucinação por Preenchimento de Lacunas:** Quando um relato de incidente é vago, o LLM tende a completar o diagnóstico para parecer útil. Isso foi observado nos testes preliminares, onde o modelo sugeriu falha de DNS sem menção a rede no texto original.
3. **Vulnerabilidade a Injeção de Prompt:** Como o modelo processa instruções e dados no mesmo fluxo de tokens, um texto malicioso inserido no corpo de um e-mail pode tentar alterar o comportamento do assistente.
4. **Exposição de Dados (LGPD):** Textos de chamados frequentemente contêm nomes completos, CPFs, telefones e endereços IP privados, exigindo sanitização prévia antes do envio ao modelo.
