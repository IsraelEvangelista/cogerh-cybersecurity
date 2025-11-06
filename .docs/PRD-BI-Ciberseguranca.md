# Documento de Requisitos de Produto (PRD) para BI de Cibersegurança

## Avaliação de Maturidade em Cibersegurança - COGERH (2021 x 2025)

Este documento consolida e detalha as informações da "Avaliação de Maturidade em Cibersegurança" realizada na Companhia de Gestão de Recursos Hídricos (COGERH), comparando o cenário de 2021 com o de 2025. O objetivo é servir como base para a criação de um **Product Requirements Document (PRD)** para um **Business Intelligence (BI) de Cibersegurança**, garantindo que todos os indicadores e dados necessários para a visualização e análise de evolução da maturidade sejam contemplados.

---

## 1. Visão Geral da Avaliação

### 1.1. Metodologia e Escopo

A avaliação de maturidade em cibersegurança da COGERH foi realizada com base em frameworks de segurança reconhecidos internacionalmente, como o **CIS Controls (versão 7.1)** e o **NIST Cybersecurity Framework (CSF) (versão 1.1)**.

O escopo da avaliação abrangeu 26 Controles de Segurança Críticos (CSCs), analisando a implementação, formalização e eficácia das práticas de segurança da informação na organização.

### 1.2. Tabela de Níveis de Maturidade em Segurança da Informação

A avaliação utiliza uma escala de maturidade para classificar o nível de implementação de cada controle, conforme detalhado na tabela a seguir:

| Nível | Nome | Descrição |
| :---: | :---: | :--- |
| **0** | Inexistente | Nenhum processo implementado. O controle não é executado, documentado ou reconhecido. |
| **1** | Ad Hoc | Processo informal, executado de forma reativa, sem padronização, documentação ou repetibilidade. |
| **2** | Gerenciável | Há execução parcial ou informal com conhecimento da equipe, mas sem processo formalizado. |
| **3** | Definido | O controle está documentado, com políticas e procedimentos padronizados e aplicados. |
| **4** | Medido | O controle é aplicado, monitorado, revisado regularmente e possui indicadores de desempenho. |
| **5** | Otimizado | O controle está integrado à estratégia da organização, é automatizado e constantemente melhorado. |

**Aplicação na COGERH (2025):**
*   **Nível 1 (Ad Hoc):** Práticas realizadas de forma isolada ou não documentada.
*   **Nível 2 (Gerenciável):** Equipe executa, mas sem política ou fluxo formal.
*   **Nível 3 (Definido):** Processo implantado com documentação e aplicação consistente.
*   **Nível 4 e 5 (Avançado):** Apenas alguns itens (ex: backups) se aproximam de monitoramento ou automação avançada.

---

## 2. Análise Comparativa Global (2021 x 2025)

### 2.1. Evolução da Maturidade Geral

A COGERH demonstrou uma evolução significativa na maturidade em cibersegurança entre 2021 e 2025, com um aumento de **42 pontos percentuais** na média geral.

| Métrica | 2021 | 2025 | Evolução |
| :--- | :---: | :---: | :---: |
| **Maturidade Média Geral** | **16%** | **58%** | **+42 p.p.** |
| **Classificação Média** | AD HOC (Nível 1) | GERENCIADO (Nível 2) | Melhoria de 1 Nível |

### 2.2. Análise Qualitativa da Evolução

| Categoria | Avanços Significativos (2025) | Áreas que Necessitam Atenção (2025) |
| :--- | :--- | :--- |
| **Controles Técnicos** | Implementação de inventário automatizado (OCS), proteção contra malware (Kaspersky/Check Point), controle de portas e protocolos (Firewall). | Ausência de Hardening formalizado, falta de cofre de senhas (PAM), ausência de EDR/Sandbox. |
| **Governança e Processos** | Formalização de políticas de uso de internet/e-mail, controle de acesso a dados via AD e chamados, política de backup. | Ausência de Plano de Resposta a Incidentes (PRI), falta de programa estruturado de conscientização, ausência de testes de penetração (Pentest/Red Team). |

---

## 3. Detalhamento dos Controles de Segurança Críticos (CSCs)

A seguir, o detalhamento de cada um dos 26 CSCs, com informações comparativas e requisitos para o BI.

### 3.1. CSC 01 – Inventário e controle de ativos de Hardware

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 10% | 90% |
| **Classificação** | Inexistente (AD HOC) | Automatizado (GERENCIADO) |

**Situação em 2021:** Inexistente. Uso do OCS Inventory desatualizado (última carga em 2019 via planilha Excel). Sem auditoria periódica formalizada. Sem detecção automatizada de dispositivos não autorizados.

**Situação Atual (2025):**
*   **Inventário automatizado:** Cliente OCS instalado em todos os dispositivos com atualização diária.
*   **Auditoria periódica:** Realizada regularmente pela equipe da GETIN.
*   **Detecção de dispositivos não autorizados:** Controle via filtro de MAC address implementado.
*   **Pontos Positivos:** Inventário completo e automatizado, auditoria ativa e regular, controle de acesso à rede baseado em MAC address.
*   **Pontos para Nível DEFINIDO:** Falta de procedimento técnico formalizado, ausência de integração com CMDB, ausência de alertas automáticos sobre novos dispositivos.

### 3.2. CSC 02 – Inventário e controle de ativos de Software

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 10% | 60% |
| **Classificação** | Inexistente (AD HOC) | Automatizado (GERENCIADO) |

**Situação em 2021:** Inventário feito manualmente ou sob demanda. Sem listas de softwares homologados ou proibidos. Sem controle de obsolescência.

**Situação Atual (2025):**
*   **Inventário de software:** Automatizado via OCS, atualizado diariamente.
*   **Lista de softwares permitidos/proibidos:** Não existe política formal de whitelist/blacklist. Blacklist passiva via Kaspersky.
*   **Controle de obsolescência:** Sem processo regular e documentado.
*   **Pontos Positivos:** Automação do inventário via OCS, integração de inventário físico e lógico.
*   **Pontos para Nível DEFINIDO:** Ausência de política formal de software homologado/proibido, falta de processo definido para revisão periódica de softwares obsoletos, ausência de whitelist ativa.

### 3.3. CSC 03 – Gerenciamento Contínuo de Vulnerabilidade

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 15% | 70% |
| **Classificação** | Ausente (AD HOC) | Monitorado (GERENCIADO) |

**Situação em 2021:** Ausente.

**Situação Atual (2025):**
*   **Ferramenta de varredura:** Nenhuma específica (Nessus, OpenVAS).
*   **Prevenção de ameaças:** Check Point com IPS/Threat Prevention ativo.
*   **Monitoramento:** Zabbix monitora disponibilidade e alguns parâmetros de segurança. Kaspersky em endpoints.
*   **Pontos Positivos:** Firewall Check Point com IPS ativo, Zabbix para monitoramento de serviços, Kaspersky para proteção em endpoints.
*   **Pontos para Nível DEFINIDO:** Não há varredura proativa e sistemática de vulnerabilidades, faltam procedimentos definidos para priorização e correção, sem centralização em SIEM.

### 3.4. CSC 04 – Uso Controlado de Acesso Privilegiado

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 30% | 60% |
| **Classificação** | Parcial (AD HOC) | Separação Aplicada (GERENCIADO) |

**Situação em 2021:** Uso do Samba 4 como AD. Sem segregação clara de contas administrativas e pessoais. Sem MFA, cofre de senhas ou auditoria de ações privilegiadas.

**Situação Atual (2025):**
*   **Segregação de contas:** Sim, contas separadas para administradores.
*   **Política de senhas e acesso privilegiado:** Existe política documentada.
*   **Cofre de senhas (Password Vault):** Não implementado.
*   **MFA para contas privilegiadas:** Não utilizado.
*   **Pontos Positivos:** Separação de contas administrativas e pessoais, política formalizada para senhas e contas administrativas.
*   **Pontos para Nível DEFINIDO:** Ausência de cofre de senhas, MFA não aplicado, sem rastreabilidade de logs de ações privilegiadas.

### 3.5. CSC 05 – Configurações Seguras para Hardware e Software

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 20% | 55% |
| **Classificação** | Informal (AD HOC) | Imagens Padrão (GERENCIADO) |

**Situação em 2021:** Criação de imagens padrão via Citrix XenServer. Ausência de hardening formal. Sem revisão periódica ou monitoramento de alterações.

**Situação Atual (2025):**
*   **Padrão de instalação:** Sim, há checklist com softwares padrão utilizados.
*   **Uso de imagens padrão:** Imagens padrão são utilizadas nas instalações.
*   **Aplicação de hardening:** Não formalizado / parcialmente aplicado.
*   **Revisão periódica/Monitoramento:** Não realizada/Não implementado.
*   **Pontos Positivos:** Uso de imagens padrão evita variações e reduz superfície de ataque, checklists favorecem padronização.
*   **Pontos para Nível DEFINIDO:** Ausência de hardening formalizado (CIS Benchmarks), falta de revisão periódica das imagens, sem controle de alteração de arquivos de configuração (FIM).

### 3.6. CSC 06 – Manutenção, Monitoramento e Análise de Logs de Auditoria

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 15% | 70% |
| **Classificação** | Ausente (AD HOC) | Monitoramento Ativo (GERENCIADO) |

**Situação em 2021:** Coleta parcial de logs em sistemas Linux. Ausência de centralização de logs. Sem análise contínua ou estrutura formal de correlação.

**Situação Atual (2025):**
*   **Dispositivos com logs:** Firewalls, servidores e endpoints (Windows/Linux).
*   **Monitoramento ativo:** Via Zabbix para servidores. Firewall Check Point e Kaspersky emitem alertas.
*   **Centralização/Correlação:** Logs analisados de forma individual, não há SIEM ou servidor unificado de logs.
*   **Pontos Positivos:** Zabbix implantado com alertas ativos, Check Point com Threat Prevention, logs relevantes emitidos pela infraestrutura.
*   **Pontos para Nível DEFINIDO:** Ausência de servidor central de logs (SIEM), não há correlação entre eventos de diferentes fontes, sem revisão periódica dos logs para análise forense.

### 3.7. CSC 07 – Proteções de E-mail e Navegador Web

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 20% | 65% |
| **Classificação** | Fraca (AD HOC) | Múltiplas Camadas (GERENCIADO) |

**Situação em 2021:** Fraca.

**Situação Atual (2025):**
*   **Solução de e-mail:** Zimbra com Antispam e Antivírus ativo.
*   **Proteção Web:** Check Point com Threat Prevention, Proxy e controle de navegação por categorias.
*   **Políticas:** Política de uso da internet e de e-mail corporativo formalizadas.
*   **Proteção contra Spoofing:** Não informado (recomendação de avaliação de SPF/DKIM/DMARC).
*   **Pontos Positivos:** Ambiente bem defendido com múltiplas camadas técnicas e normativas, padronização de navegadores.
*   **Pontos para Nível DEFINIDO:** Implementar autenticações de domínio (SPF/DKIM/DMARC) para reforçar a autenticidade das mensagens.

### 3.8. CSC 08 – Defesa Contra Malware

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 30% | 75% |
| **Classificação** | Parcial (GERENCIADO) | Robusta (DEFINIDO) |

**Situação em 2021:** Uso de antivírus nos endpoints (Kaspersky). Atualizações manuais. Sem controle de dispositivos removíveis. Monitoramento descentralizado.

**Situação Atual (2025):**
*   **Solução AV:** Kaspersky Endpoint Security.
*   **Proteção:** Proteção contra ransomware ativa. Bloqueio de comportamento malicioso implementado no Check Point.
*   **Monitoramento:** Relatórios do Kaspersky centralizados e acompanhados.
*   **Controle USB:** Presumivelmente ausente.
*   **Pontos Positivos:** Defesa robusta com múltiplas camadas (Kaspersky + Check Point), monitoramento centralizado de ameaças.
*   **Pontos para Nível DEFINIDO:** Controle de dispositivos removíveis (USB), ausência de processo formal de resposta a infecções (playbook).

### 3.9. CSC 09 – Limitação e Controle de Portas, Protocolos e Serviços de Rede

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 20% | 85% |
| **Classificação** | Fraco (AD HOC) | Postura Deny All (DEFINIDO) |

**Situação em 2021:** Fraco.

**Situação Atual (2025):**
*   **Política de Firewall:** Check Point bloqueia todas as portas por padrão (deny all).
*   **Segmentação:** Redes separadas fisicamente e via DMZ no firewall (servidores, VPN, interna).
*   **Bloqueio de serviços:** Implementado por padrão nos sistemas e infraestrutura.
*   **Auditoria/Documentação:** Não informado (recomendação de revisão periódica e formalização).
*   **Pontos Positivos:** Postura de segurança por padrão (deny all), segmentação entre redes críticas, DMZs bem definidas.
*   **Pontos para Nível DEFINIDO:** Revisão periódica das regras de firewall, formalização e documentação das exceções e regras aplicadas.

### 3.10. CSC 10 – Capacitação e Treinamento de Conscientização em Segurança

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 10% | 40% |
| **Classificação** | Inexistente (AD HOC) | Comunicados Periódicos (GERENCIADO) |

**Situação em 2021:** Não havia programa de conscientização estruturado. Nenhuma campanha formal de segurança.

**Situação Atual (2025):**
*   **Programa estruturado:** Não existe.
*   **Campanhas:** Apenas comunicados periódicos sobre SPAM e prevenção.
*   **Simulações práticas:** Não aplicadas.
*   **Registro/Controle:** Inexistente.
*   **Pontos Positivos:** Início de ações educativas com comunicados sobre SPAM.
*   **Pontos para Nível DEFINIDO:** Falta de um programa formal de conscientização, ausência de treinamentos periódicos com comprovação, sem simulações ou campanhas práticas (phishing controlado).

### 3.11. CSC 11 – Configuração Segura para Dispositivos de Rede

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 10% | 50% |
| **Classificação** | Inexistente (AD HOC) | Padrões Básicos (GERENCIADO) |

**Situação em 2021:** Sem padronização de configuração. Diversos equipamentos com credenciais padrão não alteradas. Sem backup automático de configuração.

**Situação Atual (2025):**
*   **Hardening:** Não implementado.
*   **Padrão de configuração:** Existe padrão técnico entre os dispositivos.
*   **Credenciais padrão:** Realizada a alteração.
*   **Backups/Controle de Versão:** Não informado/Inexistente.
*   **Pontos Positivos:** Padrão de configuração unificado, credenciais padrão alteradas.
*   **Pontos para Nível DEFINIDO:** Falta de hardening formalizado (desativar Telnet, SNMPv1/v2), sem backup automatizado das configurações, falta de rastreabilidade de mudanças.

### 3.12. CSC 12 – Defesa Contra Ameaças Sem Arquivo (Fileless Malware)

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 10% | 60% |
| **Classificação** | Inexistente (AD HOC) | Bloqueio de Execução (GERENCIADO) |

**Situação em 2021:** Inexistente.

**Situação Atual (2025):**
*   **Execução de PowerShell e CMD:** Bloqueada por padrão (requer admin).
*   **Privilégios administrativos:** Bloqueados nas estações.
*   **Sandbox/EDR:** Ausente/Não implementada.
*   **Pontos Positivos:** Excelente controle de privilégio mínimo nas estações (bloqueio de PowerShell/CMD), Check Point compensa com análise comportamental de tráfego.
*   **Pontos para Nível DEFINIDO:** Implementar sandbox (opcional via Check Point) e ampliar monitoração de processos nas estações (ex: via Sysmon + Wazuh).

### 3.13. CSC 13 – Proteção de Dados Sensíveis

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 20% | 75% |
| **Classificação** | Fraco (AD HOC) | Backup Sólido (GERENCIADO ALTO) |

**Situação em 2021:** Backup parcial, sem política formal. Sem criptografia nos dados ou nas cópias. Sem controle de armazenamento externo.

**Situação Atual (2025):**
*   **Política de backup:** Existente.
*   **Rotina de backup:** Diária (incremental), full aos finais de semana.
*   **Meio/Local:** Fitas LTO via Tape Library, ambiente externo (sala cofre em empresa de TI).
*   **Criptografia:** Não implementada.
*   **Política de destruição:** Inexistente.
*   **Pontos Positivos:** Backup sólido e estruturado (incremental + full), armazenamento externo seguro, política de backup existente.
*   **Pontos para Nível DEFINIDO:** Ausência de criptografia nos dados em repouso e nas cópias, sem política de destruição segura de dados sensíveis.

### 3.14. CSC 14 – Controle de Acesso Baseado em Necessidade de Conhecimento

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 25% | 70% |
| **Classificação** | Fraco (AD HOC) | Acesso Controlado (GERENCIADO) |

**Situação em 2021:** Pastas compartilhadas com controle básico por setor. Sem individualização por cargo. Revisões raramente feitas.

**Situação Atual (2025):**
*   **Segregação:** Implementada por grupos/setores. Permissões refinadas por cargo ou função.
*   **Gestão de acessos:** Baseada no "menor privilégio".
*   **Processo de solicitação:** Realizado via sistema de chamados interno.
*   **Revisão periódica:** Realizada.
*   **Pontos Positivos:** Segmentação bem definida, permissões controladas com base no menor privilégio, revisões periódicas e rastreáveis.
*   **Pontos para Nível DEFINIDO:** Garantir que o ciclo de revisão periódica também seja documentado no sistema de chamados.

### 3.15. CSC 15 – Gerenciamento de Acesso e Autenticação (Contas e Senhas)

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 30% | 55% |
| **Classificação** | Parcial (GERENCIADO) | Controle de Contas (GERENCIADO) |

**Situação em 2021:** Parcial.

**Situação Atual (2025):**
*   **MFA/Política de senhas:** Inexistente.
*   **Controle de contas inativas:** Realizado manualmente via chamados. Bloqueio de contas em férias ou afastamento é rotineiro.
*   **Contas integradas:** 100% integradas ao AD da COGERH.
*   **Pontos Positivos:** Controle de contas organizado, bloqueio de acessos inativos eficaz, contas integradas ao AD.
*   **Pontos para Nível DEFINIDO:** Falta de MFA e de política de senhas documentada (complexidade, validade, histórico).

### 3.16. CSC 16 – Monitoramento e Controle de Contas Privilegiadas

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 10% | 40% |
| **Classificação** | Inexistente (AD HOC) | Segregação (GERENCIADO) |

**Situação em 2021:** Inexistente.

**Situação Atual (2025):**
*   **Segregação:** Contas de serviço separadas de contas de usuários. Contas com privilégios elevados controladas.
*   **Auditoria/Alerta:** Não implementada.
*   **Processo formal:** Inexistente para contas técnicas (criação e expiração).
*   **Pontos Positivos:** Há organização e separação entre tipos de conta, controle manual dos acessos privilegiados é conhecido.
*   **Pontos para Nível DEFINIDO:** Sem processo formal para criação/expiração de contas técnicas, ausência de monitoramento ou logging automático para criação/alteração de contas críticas.

### 3.17. CSC 17 – Segurança no Ciclo de Vida de Aplicações (DevSecOps)

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 10% | 60% |
| **Classificação** | Inexistente (AD HOC) | GitLab e Revisão Manual (GERENCIADO) |

**Situação em 2021:** Desenvolvimento interno sem práticas de segurança. Sem controle de versão. Sem envolvimento da equipe de segurança.

**Situação Atual (2025):**
*   **Controle de versão:** GitLab utilizado.
*   **Verificação de vulnerabilidades:** Verificações manuais por analista de segurança.
*   **Práticas DevSecOps/Testes:** Não formalizadas/Inexistentes (SAST, DAST).
*   **Pontos Positivos:** GitLab implementado, verificações manuais por analista de segurança.
*   **Pontos para Nível DEFINIDO:** Falta de testes automáticos de segurança (SAST/DAST), ausência de política formal de desenvolvimento seguro (OWASP Top 10).

### 3.18. CSC 18 – Treinamento em Segurança para Desenvolvedores e Analistas

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 0% | 40% |
| **Classificação** | Inexistente (AD HOC) | Revisão de Código (GERENCIADO) |

**Situação em 2021:** 0%.

**Situação Atual (2025):**
*   **Capacitação periódica:** Inexistente.
*   **Plano de conscientização:** Inexistente.
*   **Revisão de código-fonte:** Realizada (parcialmente).
*   **Diretrizes documentadas:** Inexistentes.
*   **Pontos Positivos:** Equipe ativa de desenvolvimento e revisão de código em funcionamento, boas práticas aplicadas espontaneamente.
*   **Pontos para Nível DEFINIDO:** Ausência de plano de capacitação técnica para desenvolvimento seguro, falta de padronização das práticas de segurança, ausência de referência formal à OWASP.

### 3.19. CSC 19 – Proteção de Dispositivos Móveis e BYOD

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 20% | 55% |
| **Classificação** | Fraca (AD HOC) | Controle de Acesso (GERENCIADO) |

**Situação em 2021:** Fraca.

**Situação Atual (2025):**
*   **Uso:** Smartphones fornecidos pela empresa (não BYOD).
*   **Controle de acesso:** Por MAC address (whitelist) no Check Point.
*   **MDM:** Inexistente.
*   **Criptografia:** Ativa nos dispositivos corporativos.
*   **Senha/Biometria:** Não implementada.
*   **Política/Termo:** Inexistente.
*   **Pontos Positivos:** Bloqueio por MAC address, uso exclusivo de dispositivos corporativos, criptografia ativa.
*   **Pontos para Nível DEFINIDO:** Ausência de MDM, sem senha ou biometria obrigatória, falta de política ou diretriz formal sobre uso.

### 3.20. CSC 20 – Gestão de Contas e Acessos (PAM)

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 20% | 50% |
| **Classificação** | Fraca (AD HOC) | Acesso Controlado (GERENCIADO) |

**Situação em 2021:** Fraca.

**Situação Atual (2025):**
*   **Contas administrativas:** Separadas por usuário da GETIN.
*   **Acesso administrativo:** Concedido de forma temporária (Just-in-Time).
*   **Auditoria/Revisão:** Não realizada/Inexistente.
*   **Cofre de senhas (PAM/Vault):** Inexistente.
*   **Pontos Positivos:** Controle de escopo bem definido (apenas GETIN), acesso administrativo temporário (Just-in-Time), criação de contas via chamados.
*   **Pontos para Nível DEFINIDO:** Ausência de auditoria periódica, inexistência de cofre de senhas, falta de revisão periódica de acessos.

### 3.21. CSC 21 – Controle de Acesso a Dados (Data Access Management)

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 30% | 65% |
| **Classificação** | Parcial (AD HOC) | Processo Formal (GERENCIADO) |

**Situação em 2021:** Parcial.

**Situação Atual (2025):**
*   **Controle de acesso:** Por grupos no AD, segregação por setor/cargo.
*   **Processo:** Formal via sistema de chamados, solicitação pelo superior imediato.
*   **Revisão/Revogação:** Revisão periódica e revogação manual por desligamento.
*   **Monitoramento/Alerta:** Inexistente.
*   **Política de classificação:** Inexistente.
*   **Pontos Positivos:** Boas práticas operacionais consolidadas, processo formal via chamados, logs de acesso mantidos via Samba 4.
*   **Pontos para Nível DEFINIDO:** Ausência de política de classificação de dados, falta de controle formal sobre compartilhamento externo de dados.

### 3.22. CSC 22 – Monitoramento e Gerenciamento de Uso de Software

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 15% | 60% |
| **Classificação** | Ausente (AD HOC) | OCS + Kaspersky (GERENCIADO) |

**Situação em 2021:** Ausente.

**Situação Atual (2025):**
*   **Inventário:** OCS Inventory (apenas estações de trabalho).
*   **Detecção/Bloqueio:** Bloqueio de instalação por usuários comuns. Kaspersky Application Control disponível.
*   **Lista formal:** Não formalizada (apenas lista interna da GETIN).
*   **Controle de licenciamento:** Parcial (sem ferramenta automatizada).
*   **Pontos Positivos:** Uso de OCS Inventory, controle técnico eficaz via bloqueio de instalação, softwares licenciados corretamente.
*   **Pontos para Nível DEFINIDO:** Cobertura incompleta do OCS (servidores), ausência de política formalizada de padronização de software, sem controle formal sobre software fora de suporte.

### 3.23. CSC 23 – Proteção contra Engenharia Social

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 10% | 40% |
| **Classificação** | Inexistente (AD HOC) | Comunicação Passiva (GERENCIADO) |

**Situação em 2021:** Inexistente.

**Situação Atual (2025):**
*   **Treinamentos/Simulações:** Não realizados/Nunca realizadas.
*   **Campanhas:** Sim – Apenas e-mails periódicos educativos.
*   **Registro/RH:** Inexistente/Não participa.
*   **Ferramentas:** Kaspersky, Checkpoint, Antispam.
*   **Pontos Positivos:** Política formalizada de uso de e-mail e redes sociais, ambiente com camadas de proteção técnica eficazes.
*   **Pontos para Nível DEFINIDO:** Falta de treinamento estruturado, inexistência de simulações de ataque (phishing), RH não participa do processo.

### 3.24. CSC 24 – Testes de Penetração e Red Teaming

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 0% | 10% |
| **Classificação** | Inexistente (AD HOC) | Profissional Dedicado (AD HOC) |

**Situação em 2021:** Inexistente.

**Situação Atual (2025):**
*   **Testes de penetração/Red teaming:** Nunca realizados.
*   **Frequência/Relatórios:** Inexistente.
*   **Ferramentas de análise:** Nenhuma em uso atualmente.
*   **Equipe:** Sim – 1 profissional de segurança da informação.
*   **Pontos Positivos:** Presença de profissional dedicado à área de segurança da informação.
*   **Pontos Críticos:** Ausência total de testes proativos (pentest/red team), falta de ferramentas de varredura periódica automatizada (OpenVAS, Nessus).

### 3.25. CSC 25 – Plano de Resposta a Incidentes de Segurança (PRI)

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 10% | 50% |
| **Classificação** | Inexistente (AD HOC) | DPO Designado (INICIAL) |

**Situação em 2021:** Inexistente.

**Situação Atual (2025):**
*   **Documento formal (PRI):** Inexistente.
*   **Registro de incidentes:** Sim – Sistema de chamados internos.
*   **DPO:** Sim – Sr. Hugo Bezerra (designado).
*   **Procedimentos formais:** Não definidos (tudo informal).
*   **Simulações:** Não realizadas.
*   **Notificação ANPD/CGE:** Não definido.
*   **Pontos Positivos:** Sistema de chamados cobre registros de incidentes comuns, DPO formalmente designado.
*   **Pontos Críticos:** Ausência completa de plano de resposta a incidentes, processos de resposta informais, não há definição clara de classificação de incidentes.

### 3.26. CSC 26 – Redundância e Continuidade de Serviços Críticos

| Métrica | 2021 | 2025 |
| :--- | :---: | :---: |
| **Maturidade (%)** | 20% | 60% |
| **Classificação** | Inexistente (AD HOC) | Redundância Técnica (EM PROGRESSO) |

**Situação em 2021:** Inexistente.

**Situação Atual (2025):**
*   **Mapeamento de serviços críticos:** Sim – Documentado internamente pela GETIN.
*   **Classificação/RTO/RPO:** Não existe/Não definidos formalmente.
*   **Redundância:** Sim – Links Starlink, firewall Check Point, storage Dell com RAID, AD replicado.
*   **Backups:** Automatizados, testados e off-site (LTO).
*   **BCP/DRP:** Não existe.
*   **Simulação/Testes:** Não realizados.
*   **Pontos Positivos:** GETIN possui domínio técnico das rotinas, redundância real de infraestrutura, backups automatizados e testados.
*   **Pontos Críticos:** Ausência total de classificação por criticidade, RTO e RPO, inexistência de plano formal (BCP/DRP), simulações e testes de falhas não existem.

---

## 4. Recomendações e Próximos Passos (PRD para BI)

### 4.1. Requisitos de Dados para o BI

O BI de Cibersegurança deve ser capaz de visualizar e analisar os seguintes dados, extraídos do detalhamento acima:

1.  **Maturidade por CSC (Série Histórica):**
    *   `CSC_ID` (01 a 26)
    *   `CSC_Nome`
    *   `Ano` (2021, 2025)
    *   `Percentual_Maturidade` (0-100%)
    *   `Nivel_Maturidade` (AD HOC, GERENCIADO, DEFINIDO, etc.)
2.  **Análise Qualitativa por CSC:**
    *   `CSC_ID`
    *   `Situacao_2021` (Texto descritivo)
    *   `Situacao_2025` (Texto descritivo)
    *   `Pontos_Positivos` (Lista de itens)
    *   `Pontos_Melhoria` (Lista de itens)
3.  **Maturidade por Categoria (Agregação):**
    *   `Categoria` (Ex: Controles Técnicos, Governança e Processos)
    *   `Ano`
    *   `Percentual_Medio`
4.  **Recomendações:**
    *   `CSC_ID`
    *   `Recomendacao_Prioritaria` (Texto)
    *   `Recomendacao_Complementar` (Lista de itens)

### 4.2. Requisitos de Visualização (Exemplos de Dashboards)

*   **Dashboard 1: Evolução da Maturidade:** Gráfico de barras comparando o percentual de maturidade de 2021 e 2025 para cada um dos 26 CSCs.
*   **Dashboard 2: Status Atual (2025):** Gráfico de pizza ou radar mostrando a distribuição dos CSCs por Nível de Maturidade (AD HOC, GERENCIADO, DEFINIDO).
*   **Dashboard 3: Foco em Risco:** Tabela ou gráfico de barras destacando os CSCs com menor percentual de maturidade em 2025 (ex: CSC 24 - Testes de Penetração, CSC 10 - Conscientização).
*   **Dashboard 4: Detalhamento:** Ao clicar em um CSC, exibir um painel com a Situação 2021, Situação 2025, Pontos Positivos e Pontos de Melhoria.

---

**Fim do Documento**
