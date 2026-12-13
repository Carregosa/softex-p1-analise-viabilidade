# P1 — Análise de Viabilidade de Sistemas Agentes e LLMs

**Autor:** Paulo Roberto Carregosa Luiz  
**Curso / Trilha:** SOFTEX — Sistemas Agentes (2026)  
**Repositório:** https://github.com/Carregosa/softex-p1-analise-viabilidade  
**Memorando Técnico:** [MEMORANDO_TECNICO.md](./MEMORANDO_TECNICO.md)  
**Vídeo de Apresentação:** [Assistir no YouTube (Não Listado)](https://youtu.be/SEU_LINK_AQUI)  

---

## 1. Resumo do Caso e Objetivo do Projeto
Este projeto avalia a viabilidade técnica, operacional, ética e legal da adoção de Modelos de Linguagem Grandes (LLMs) na triagem e resposta inicial de incidentes em operações de monitoramento e suporte técnico (NOC/SOC). 

O objetivo é identificar com rigor empírico:
- Onde a IA agrega valor real com supervisão humana (*Human-in-the-Loop*);
- Onde soluções determinísticas tradicionais (regras de ITSM, Zabbix ou scripts Python) são mais seguras, rápidas e econômicas;
- Onde a automação por IA deve ser evitada devido a riscos operacionais e de privacidade (LGPD).

---

## 2. Estrutura do Repositório

```text
├── README.md                     # Visão geral, instruções e links da entrega
├── MEMORANDO_TECNICO.md          # Artefato principal com análise, testes e recomendações
└── casos_teste.txt               # Prompts protótipos e entradas auxiliares dos testes
